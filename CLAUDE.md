# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Rust web service project named `zero2prod` built with Actix-Web. It appears to be following the "Zero to Production in Rust" book/tutorial series (based on the directory structure path).

## Key Technologies

- **Framework**: Actix-Web 4.x for HTTP server
- **Runtime**: Tokio async runtime with multi-threaded executor
- **Edition**: Rust 2024

## Development Commands

### Building and Running
```bash
cargo build                 # Build the project
cargo run                   # Run the application (starts server on 127.0.0.1:8000)
cargo check                 # Fast check without building
```

### Testing
```bash
cargo test                  # Run all tests
cargo test <test_name>      # Run a specific test
cargo test -- --nocapture   # Run tests with stdout output
```

### Code Quality
```bash
cargo clippy                # Run Clippy linter
cargo fmt                   # Format code
cargo fmt -- --check        # Check formatting without modifying
cargo llvm-cov              # Generate code coverage report
```

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration. The workflow is defined in `.github/workflows/general.yml`.

### CI Jobs (run in parallel)
1. **Test** - Runs `cargo test --verbose` to execute all tests
2. **Format** - Runs `cargo fmt --all -- --check` to verify code formatting
3. **Clippy** - Runs `cargo clippy -- -D warnings` to catch common mistakes (fails on warnings)
4. **Coverage** - Generates code coverage report using `cargo-llvm-cov` and uploads to Codecov

### CI Triggers
- Push to `master` branch
- All pull requests targeting `master`

### Local CI Simulation
Before pushing, run these commands locally to catch issues:
```bash
cargo test                  # Run tests
cargo fmt --all             # Format code
cargo clippy -- -D warnings # Check for clippy warnings
cargo llvm-cov              # Check code coverage
```

## Application Architecture

### HTTP Server Structure
- The application uses Actix-Web's `HttpServer` with the Tokio async runtime
- Server binds to `127.0.0.1:8000` by default
- Routes are configured in the `App` factory closure within `HttpServer::new()`

### Current Routes
- `GET /` - Returns "Hello World!"
- `GET /{name}` - Returns "Hello {name}!" with dynamic path parameter
- `GET /health_check` - Health check endpoint that returns 200 OK

### Entry Point
- `main()` function is marked with `#[tokio::main]` macro to set up async runtime
- Returns `Result<(), std::io::Error>` to handle server binding errors

## Code Patterns

- The application uses Actix-Web's extractors (e.g., `HttpRequest`) for accessing request data
- Handlers return types implementing `Responder` trait
- Path parameters are extracted using `req.match_info().get()`
