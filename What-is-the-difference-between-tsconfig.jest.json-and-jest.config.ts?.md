## 🧭 tsconfig.jest.json: TypeScript Compiler Configuration for Tests
This file configures how TypeScript compiles your test files. It’s used by tools like ts-jest to ensure that TypeScript understands and correctly compiles your test code.

Ensures compatibility with Jest’s runtime (e.g., CommonJS modules)
Includes Jest type definitions
Limits compilation scope to test-related files
## ⚙️ jest.config.ts: Jest Runtime Configuration
This file configures how Jest runs your tests, including:

- Test environment (e.g., node, jsdom)
- File matching patterns
- Setup files
- Coverage collection
- Integration with TypeScript via ts-jest