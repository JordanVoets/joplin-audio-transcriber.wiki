# Adding a New Transcription Service

To add a new transcription service to the plugin, follow these steps:

## Step 1: Create the Service Implementation

Create a new TypeScript file in the `src/services/` directory (e.g., `MyServiceTranscriptionService.ts`) that implements the `ITranscriptionService` interface:

```typescript
import { ITranscriptionService, TranscriptionServiceConfig } from './ITranscriptionService';

/**
 * My Custom Service implementation of the transcription service.
 */
export class MyServiceTranscriptionService implements ITranscriptionService {
	private readonly config: TranscriptionServiceConfig;

	constructor(config: TranscriptionServiceConfig) {
		this.config = config;
	}

	async transcribe(audioData: Blob, fileName: string, mimeType: string): Promise<string> {
		// Implement your transcription logic here
		// Use this.config.apiKey, this.config.model, etc.
		
		// Example:
		const apiEndpoint = 'https://api.myservice.com/transcribe';
		
		const formData = new FormData();
		formData.append('audio', audioData, fileName);
		formData.append('api_key', this.config.apiKey);
		
		if (this.config.model) {
			formData.append('model', this.config.model);
		}
		
		const response = await fetch(apiEndpoint, {
			method: 'POST',
			body: formData,
		});
		
		if (!response.ok) {
			const errorText = await response.text();
			throw new Error(`My Service API error: ${errorText}`);
		}
		
		const data = await response.json();
		return data.transcription;  // Adjust based on your API response
	}
}
```

## Step 2: Register the Service

Open `ServiceRegistry.ts` and add your service to the `SERVICES` object:

```typescript
import { MyServiceTranscriptionService } from './MyServiceTranscriptionService';

export const SERVICES: Record<string, ServiceRegistration> = {
	'openai': { constructor: OpenAITranscriptionService, displayName: 'OpenAI Whisper' },
	'gemini': { constructor: GeminiTranscriptionService, displayName: 'Google Gemini' },
	'myservice': { constructor: MyServiceTranscriptionService, displayName: 'My Service' },
	// Add more services here...
};
```

That's it! Your service will now:
- Appear in the provider dropdown in settings
- Be available for use when selected by the user
- Receive the configured API key, model, language, and custom prompt settings

## Available Configuration

Services receive a `TranscriptionServiceConfig` object with:
- `apiKey: string` - The API key from settings
- `model?: string` - Optional model selection
- `language?: string` - Optional language code
- `customPrompt?: string` - Optional custom prompt/instruction

## Interface Requirements

Your service must implement the `ITranscriptionService` interface:

```typescript
interface ITranscriptionService {
	transcribe(audioData: Blob, fileName: string, mimeType: string): Promise<string>;
}
```

The `transcribe` method should:
- Accept audio data as a Blob, along with the file name and MIME type
- Return a Promise that resolves to the transcribed text as a string
- Throw an error if transcription fails
