# Wealthfolio Web Deployment

## Running locally

```bash
pnpm build
cargo run --manifest-path src-server/Cargo.toml
```

The server listens on `WF_LISTEN_ADDR` (default `0.0.0.0:8080`).

## Docker

To build the container image:

```bash
docker build -t wealthfolio-web .
```

Run the image:

```bash
docker run -p 8080:8080 -v $(pwd)/data:/data wealthfolio-web
```

Frontend assets are served from `/` and API available under `/api/v1`.
# Development Environment Setup

This project has been set up with:
- Node.js and pnpm for package management
- Rust toolchain for the backend server
- Vite for frontend development

## Quick Start

```bash
# Install dependencies
pnpm install

# Run frontend only
pnpm dev

# Run full web mode (frontend + backend)
pnpm run dev:web

# Run tests
pnpm test
```

## Testing

The project uses Vitest for unit testing. All tests should pass before committing.

### Test Files Location
- Frontend tests: `src/**/*.test.ts`
- Test utilities: `src/test/`

### Running Tests
```bash
pnpm test           # Run tests once
pnpm test:watch     # Watch mode
pnpm test:coverage  # With coverage
```

