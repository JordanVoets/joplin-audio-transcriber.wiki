# Testing Guide

This document describes the testing setup and conventions for the joplin-audio-transcriber project.

## Testing Framework

The project uses **Jest** as the testing framework with TypeScript support via `ts-jest`.

## Running Tests

### Run all tests

```bash
npm test
```

### Run tests in watch mode

Watch mode automatically re-runs tests when source files change. Useful during development:

```bash
npm run test:watch
```

## Test File Structure

Tests are organized in the `tests/` directory mirroring the `src/` directory structure:

```
tests/
├── services/
│   ├── ServiceRegistry.test.ts
│   └── TranscriptionServiceFactory.test.ts
```

## Writing Tests

### Test File Naming

- Use `.test.ts` suffix
- Place in `tests/` directory matching source structure
- Example: `src/services/ServiceRegistry.ts` → `tests/services/ServiceRegistry.test.ts`

### Best Practices

1. **One assertion concept per test** - Each test should verify one behavior
2. **Descriptive names** - Test names should describe what is being tested
3. **Arrange-Act-Assert** - Organize tests with setup, execution, and verification
4. **Mock external dependencies** - Use Jest mocks for external services
5. **Keep tests focused** - Test units in isolation

## Troubleshooting

### TypeScript errors in tests

- Ensure `@types/jest` is installed
- Check `jest.config.js` ts-jest configuration
- Verify tsconfig.json includes test files

### Module not found errors

- Check module path aliases in `jest.config.js`
- Verify file paths are correct
- Consider using absolute imports with `@/` alias

### Tests timing out

- Increase Jest timeout: `jest.setTimeout(10000);`
- Check for unresolved promises
- Mock slow operations
