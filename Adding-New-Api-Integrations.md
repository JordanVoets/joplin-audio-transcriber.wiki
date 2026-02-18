# Adding New API Integrations

This guide explains how to use the Connector/Request pattern to integrate external APIs into the plugin.

## Overview

The plugin uses a an object-oriented pattern for HTTP requests inspired by PHP's Saloon library. This pattern provides:

- **Type-safe API integrations** - Each endpoint has its own Request class
- **Centralized authentication** - Handle auth in one place per API
- **Middleware support** - Transform requests before sending
- **Response interceptors** - Validate and transform responses
- **Easy testing** - Mock individual requests or entire connectors
- **Living documentation** - Request classes serve as API documentation

## File Structure

```
src/http/
  ├── index.ts              # Main exports
  ├── types.ts              # Type definitions
  ├── Connector.ts          # Base Connector & Request classes
  ├── auth.ts               # Auth handlers
  ├── middleware.ts         # Middleware & interceptors
  ├── ResponseHandler.ts    # Response processing
  └── examples/
      ├── GitHubConnector.ts  # Example implementation
      └── usage.ts            # Usage examples
```

## Quick Start

### 1. Create a Connector

A Connector represents a specific external API (e.g., OpenAI, Gemini, Stripe).

```typescript
import { Connector } from '../http';
import { BearerTokenAuth } from '../http/auth';

export class OpenAIConnector extends Connector {
  constructor(private apiKey: string) {
    super();
    this.withAuth(new BearerTokenAuth(apiKey));
  }

  baseUrl(): string {
    return 'https://api.openai.com/v1';
  }

  protected defaultHeaders(): Record<string, string> {
    return {
      ...super.defaultHeaders(),
      'Content-Type': 'application/json',
    };
  }
}
```

### 2. Create Request Classes

Each API endpoint gets its own Request class.

```typescript
import { Request, HttpMethod } from '../http';

export class TranscribeAudioRequest extends Request<TranscriptionResponse> {
  constructor(
    private audioFile: Blob,
    private fileName: string,
    private model: string = 'whisper-1',
  ) {
    super();
  }

  method(): HttpMethod {
    return HttpMethod.POST;
  }

  endpoint(): string {
    return '/audio/transcriptions';
  }

  protected body(): unknown {
    const formData = new FormData();
    formData.append('file', this.audioFile, this.fileName);
    formData.append('model', this.model);
    return formData;
  }

  protected headers(): Record<string, string> {
    // Don't set Content-Type for FormData
    return {};
  }
}

interface TranscriptionResponse {
  text: string;
}
```

### 3. Send Requests

Use the connector to send requests.

```typescript
const connector = new OpenAIConnector(apiKey);
const response = await connector.send(
  new TranscribeAudioRequest(audioBlob, 'audio.mp3', 'whisper-1')
);

console.log(response.data.text); // The transcribed text
```

## Core Concepts

### Connector

The Connector is responsible for:

- Setting the base URL for an API
- Handling authentication
- Applying global middleware
- Managing response interceptors
- Executing HTTP requests

```typescript
abstract class Connector {
  abstract baseUrl(): string;
  
  withAuth(handler: AuthHandler): this;
  withMiddleware(middleware: RequestMiddleware): this;
  withResponseInterceptor(interceptor: ResponseInterceptor): this;
  withErrorHandler(handler: ErrorHandler): this;
  
  send<TResponse>(request: Request<TResponse>): Promise<Response<TResponse>>;
}
```

### Request

Each Request class represents a specific API endpoint:

```typescript
abstract class Request<TResponse> {
  abstract method(): HttpMethod;
  abstract endpoint(): string;
  
  protected headers(): Record<string, string>;
  protected query(): Record<string, string | number | boolean>;
  protected body(): unknown;
  
  handleResponse(response: Response<TResponse>): Promise<Response<TResponse>>;
}
```

## Authentication

### Built-in Auth Handlers

```typescript
import { BearerTokenAuth, ApiKeyAuth, BasicAuth, CustomHeaderAuth } from '../http/auth';

// Bearer Token (OAuth, API tokens)
connector.withAuth(new BearerTokenAuth('your-token'));

// API Key (custom header)
connector.withAuth(new ApiKeyAuth('your-key', 'X-API-Key'));

// Basic Authentication
connector.withAuth(new BasicAuth('username', 'password'));

// Custom Headers
connector.withAuth(new CustomHeaderAuth({
  'X-Custom-Header': 'value',
}));
```

### Custom Auth Handler

```typescript
import { AuthHandler, RequestConfig } from '../http/types';

class CustomAuth implements AuthHandler {
  constructor(private token: string) {}

  apply(config: RequestConfig): RequestConfig {
    return {
      ...config,
      headers: {
        ...config.headers,
        'Authorization': `Custom ${this.token}`,
      },
    };
  }
}

connector.withAuth(new CustomAuth('token'));
```

## Middleware

Middleware runs before the request is sent:

```typescript
import { 
  loggingMiddleware,
  customHeaderMiddleware,
  defaultQueryMiddleware 
} from '../http/middleware';

// Add logging
connector.withMiddleware(loggingMiddleware());

// Add custom headers to all requests
connector.withMiddleware(customHeaderMiddleware({
  'X-App-Version': '1.0.0',
  'User-Agent': 'JoplinAudioTranscriber/1.0',
}));

// Add default query parameters
connector.withMiddleware(defaultQueryMiddleware({
  api_version: '2024-01',
}));

// Custom middleware
connector.withMiddleware((config) => {
  console.log('Sending request to:', config.endpoint);
  return config;
});
```

## Response Interceptors

Interceptors run after receiving the response:

```typescript
import { responseLoggingInterceptor } from '../http/middleware';

// Log all responses
connector.withResponseInterceptor(responseLoggingInterceptor());

// Transform response data
connector.withResponseInterceptor(<T>(response: Response<T>) => {
  return {
    ...response,
    data: {
      ...response.data,
      fetchedAt: new Date().toISOString(),
    } as T,
  };
});
```

## Error Handling

Handle errors globally or per-request:

```typescript
import { errorLoggingHandler } from '../http/middleware';

// Log all errors
connector.withErrorHandler(errorLoggingHandler());

// Custom error handling
connector.withErrorHandler((error) => {
  if (error.status === 401) {
    console.error('Authentication failed - check your API key');
  } else if (error.status === 429) {
    console.error('Rate limit exceeded - please wait');
  }
});
```

## Testing

### Mocking a Connector

```typescript
import { RequestConfig, Response } from '../http/types';

class MockOpenAIConnector extends OpenAIConnector {
  protected async executeRequest<TResponse>(
    config: RequestConfig,
  ): Promise<Response<TResponse>> {
    // Return mock data for testing
    return {
      status: 200,
      statusText: 'OK',
      headers: {},
      data: { text: 'Mock transcription' } as TResponse,
      ok: true,
    };
  }
}

// Use in tests
const mockConnector = new MockOpenAIConnector('fake-api-key');
const response = await mockConnector.send(
  new TranscribeAudioRequest(mockBlob, 'test.mp3')
);
expect(response.data.text).toBe('Mock transcription');
```

### Mocking Individual Requests

```typescript
class MockTranscribeRequest extends TranscribeAudioRequest {
  async handleResponse(
    response: Response<TranscriptionResponse>
  ): Promise<Response<TranscriptionResponse>> {
    return {
      ...response,
      data: {
        text: 'Mocked transcription for testing',
      },
    };
  }
}

// Use in tests
const response = await connector.send(
  new MockTranscribeRequest(mockBlob, 'test.mp3')
);
```
