# Supported Audio Formats

## Overview

The Joplin Audio Transcriber plugin currently supports **MP3** and **WAV** audio formats for chunked transcription of large files. Other formats (FLAC, Opus, OGG, AAC, M4A, WebM) are **not supported** for chunking.

## Rationale

### Why Only MP3 and WAV?

When audio files exceed the service provider's size limits (e.g., 25 MB for OpenAI Whisper), the plugin automatically splits them into smaller chunks for sequential transcription. This chunking process works by splitting the audio file at byte boundaries.

**MP3 and WAV** are the only formats that can reliably handle this byte-boundary splitting:

#### MP3 (MPEG Audio Layer 3)

- **Resilient to arbitrary splits**: MP3 decoders can resynchronize by scanning for frame sync markers (`0xFFE`/`0xFFF`)
- **Frame boundary optimization**: The chunker attempts to find MP3 frame boundaries for cleaner splits
- **Proven robustness**: MP3's design anticipates potential corruption and recovers gracefully
- **Universal support**: All transcription services support MP3

#### WAV (Waveform Audio File Format)

- **No frame structure**: WAV stores raw PCM audio samples without compression frames
- **Split anywhere safely**: Can be split at any byte boundary without affecting playability
- **Simple format**: Minimal header followed by continuous sample data
- **High compatibility**: Universally supported by transcription services

### Why Other Formats Are Unsupported

#### FLAC (Free Lossless Audio Codec)

- **Cannot resynchronize**: FLAC decoders fail when encountering mid-frame splits
- **Fixed block structure**: Requires complete blocks; partial blocks cause decode errors
- **No sync recovery**: Unlike MP3, FLAC has no built-in mechanism to recover from corruption

#### Opus

- **Small frame sizes**: Frames are 2.5-60ms, making byte splits likely to corrupt frames
- **No resynchronization**: Decoder cannot recover from mid-frame data
- **Ogg container dependency**: Encapsulated in Ogg, which has its own fragility

#### OGG (Ogg Vorbis)

- **Page-based structure**: Requires complete Ogg pages; partial pages are invalid
- **No error recovery**: Missing or corrupted pages cause stream failure
- **Complex multiplexing**: Cannot reconstruct stream structure from arbitrary split points

#### AAC (Advanced Audio Coding)

- **Frame-dependent decoding**: Later frames may depend on earlier frame state
- **Various container formats**: Can be raw AAC, in MP4, or ADTS streams with different handling requirements
- **Decoder implementation varies**: Some decoders reject partial frames entirely

#### M4A (MPEG-4 Audio)

- **MP4 container**: Requires valid MP4 container structure with atom tables
- **Index-dependent**: Playback relies on metadata indexes that break with splits
- **Not streamable**: Cannot play without complete container structure

#### WebM

- **Matroska container**: Similar issues to M4A; requires complete container structure
- **Cluster-based**: Audio is organized in clusters that cannot be partially split
- **Codec variety**: Can contain Opus or Vorbis, both of which have resync issues

## Technical Implementation

### Format Validation

The audio chunker validates the MIME type before processing:

```typescript
const SUPPORTED_MIME_TYPES = [
  "audio/mpeg",
  "audio/mp3",
  "audio/wav",
  "audio/wave",
  "audio/x-wav",
];
```

Attempting to chunk an unsupported format throws an `AudioChunkingError`:

```typescript
throw new AudioChunkingError(
  `Unsupported audio format: ${mimeType}. Only MP3 and WAV formats are supported for chunking. Please convert your file to one of these formats.`
);
```

### No External Dependencies

This design decision allows the plugin to:

- **Avoid FFmpeg dependency**: No need for external binaries or native modules
- **Work in sandboxed environments**: Joplin's plugin environment restricts external process execution
- **Maintain simple deployment**: Pure JavaScript implementation with Node.js Blob/ArrayBuffer APIs
- **Ensure cross-platform compatibility**: No platform-specific build requirements

## User Guidance

When users attempt to transcribe large files in unsupported formats, they receive a clear error message directing them to convert their files to MP3 or WAV.

### Recommended Conversion Tools

Users can convert audio files using:

- **FFmpeg** (command line): `ffmpeg -i input.flac output.mp3`
- **Audacity** (GUI): File → Export → Export as MP3/WAV
- **Online converters**: CloudConvert, FreeConvert, etc.
- **OS built-in tools**: Windows Media Player, macOS QuickTime Player

## Design Trade-offs

### Advantages

- ✅ **Reliability**: Guaranteed valid chunks that can be transcribed
- ✅ **Simplicity**: No complex format-specific handling code
- ✅ **No dependencies**: Pure JavaScript implementation
- ✅ **Performance**: Fast byte-based splitting without re-encoding
- ✅ **Clear error messages**: Users know exactly what to do

### Disadvantages

- ❌ **Format limitation**: Users must convert files from other formats
- ❌ **Additional step**: Conversion required for FLAC, Opus, etc.

## Future Considerations

If broader format support becomes critical, potential approaches include:

1. **Client-side re-encoding**: Use WebAssembly FFmpeg to convert on-the-fly (didn't work when tested because of Joplin's sandbox limitations)
2. **Service-side chunking**: Some APIs accept streaming uploads or handle chunking themselves (this would require significant changes to the plugin architecture and may be limited by API capabilities)
3. **Time-based chunking**: Use format-aware libraries to split at frame/cluster boundaries (requires dependencies)

However, the current approach (MP3/WAV only) provides the best balance of reliability, simplicity, and user experience for the majority of use cases.
