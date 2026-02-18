# Adding a New Transcription Service

To add a new transcription service to the plugin, follow these steps:

## Step 1: Create the API Integration

First, create the connector and request classes for your transcription API. Follow the [Adding New API Integrations](Adding-New-Api-Integrations.md) guide to create:

- A Connector class (e.g., `MyServiceConnector`) in `src/integrations/myservice/`
- A Request class (e.g., `TranscribeRequest`) for the transcription endpoint

## Step 2: Create the Service Implementation

Create a new TypeScript file in the `src/services/` directory (e.g., `MyServiceTranscriptionService.ts`) that implements the `ITranscriptionService` interface:

```typescript
import { ITranscriptionService, TranscriptionServiceConfig } from './ITranscriptionService';
import { MyServiceConnector } from '../integrations/myservice/MyServiceConnector';
import { TranscribeRequest } from '../integrations/myservice/TranscribeRequest';

/**
 * My Custom Service implementation of the transcription service.
 */
export class MyServiceTranscriptionService implements ITranscriptionService {
	private connector: MyServiceConnector;
	private readonly config: TranscriptionServiceConfig;

	constructor(config: TranscriptionServiceConfig) {
		this.config = config;
		this.connector = new MyServiceConnector(config.apiKey);
	}

	async transcribe(audioData: Blob, fileName: string, mimeType: string): Promise<string> {
		const response = await this.connector.send(
			new TranscribeRequest(
				audioData,
				fileName,
				this.config.model,
				this.config.language
			)
		);
		
		return response.data.transcription;
	}
}
```

## Step 3: Register the Service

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
