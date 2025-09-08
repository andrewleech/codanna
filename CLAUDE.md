# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Start Commands

```bash
# Setup and initialization
cargo install --path .      # Install codanna from source
codanna init                 # Initialize .codanna directory
codanna index src --progress # Build searchable index

# Development workflow
cargo build --release       # Build optimized binary
cargo test                  # Run all tests
cargo bench                 # Run performance benchmarks
cargo clippy -- -D warnings # Lint code (CI standard)

# MCP server operations
codanna serve --watch        # Start MCP server with file watching
codanna serve --http --watch # HTTP server with OAuth
codanna mcp-test            # Verify MCP connection works

# Testing specific components
cargo test test_rust_       # Run Rust parser tests
cargo test test_python_     # Run Python parser tests
cargo test test_typescript_ # Run TypeScript parser tests
cargo test output_manager   # Run output/display tests
```

## Architecture Overview

Codanna is a code intelligence system built in Rust that provides semantic code search and analysis through the Model Context Protocol (MCP). The architecture follows a modular design:

### Core Components

**Parsing Layer** (`src/parsing/`)
- Language-agnostic parser registry with Tree-sitter integration
- Per-language parsers: Rust, Python, TypeScript, Go, PHP (each in `src/parsing/{language}/`)
- Symbol extraction, relationship tracking, and semantic analysis
- Import resolution and cross-reference building

**Storage Layer** (`src/storage/`)
- Tantivy full-text search index (`tantivy.rs`)
- Memory-mapped symbol cache for fast lookups (`symbol_cache.rs`)
- Metadata persistence and retrieval (`metadata.rs`, `persistence.rs`)

**Semantic Search** (`src/semantic/`, `src/vector/`)
- FastEmbed integration for code documentation embeddings
- HNSW vector index for similarity search
- Semantic query processing and result ranking

**MCP Interface** (`src/mcp/`)
- Model Context Protocol server implementation
- HTTP/HTTPS server support with OAuth and TLS
- Tool definitions and request/response handling
- File watching and incremental updates

**CLI Interface** (`src/main.rs`, `src/io/`)
- Clap-based command-line interface
- JSON output support for all commands
- Progress reporting and user experience enhancements

### Key Data Structures

- **Symbol**: Core abstraction for functions, methods, structs, traits, etc.
- **FileId**: Efficient file reference system
- **SymbolId**: Unique identifier for cross-references
- **DocumentIndex**: Main container for all indexed data
- **ResolutionContext**: Language-specific symbol resolution

### Language Support Architecture

Each language parser implements the `LanguageBehavior` trait with:
- AST traversal and symbol extraction
- Import/module resolution logic
- Language-specific scoping rules
- Type annotation handling (where applicable)

Currently supported: Rust, Python, TypeScript, Go, PHP
Planned: JavaScript, C#, Java, C/C++

## Development Patterns

### Adding New Language Support

1. Create directory `src/parsing/{language}/`
2. Implement `LanguageBehavior` trait in `behavior.rs`
3. Add Tree-sitter grammar dependency to `Cargo.toml`
4. Register in `src/parsing/registry.rs`
5. Add comprehensive tests in `tests/test_{language}_*.rs`

### Testing Strategy

- Integration tests in `tests/` directory use real code fixtures
- Per-language test suites cover parsing, resolution, and relationships
- Performance benchmarks validate parser speed targets (>10k symbols/sec)
- MCP schema validation ensures protocol compliance

### Performance Considerations

- Zero-allocation hot paths in parsers use borrowed string slices
- Memory-mapped storage for sub-millisecond symbol lookups
- Parallel indexing scales with CPU cores
- Incremental updates via file watching (500ms debounce)

## MCP Tools Available

When the server is running, these tools are available to Claude:

**Core Symbol Operations:**
- `find_symbol` - Exact symbol lookup by name
- `search_symbols` - Fuzzy search with filtering
- `get_calls` - Find function call dependencies
- `find_callers` - Find reverse dependencies
- `analyze_impact` - Change impact analysis

**Semantic Search:**
- `semantic_search_docs` - Natural language code search
- `semantic_search_with_context` - Enhanced contextual search

**System:**
- `get_index_info` - Index statistics and health

## Configuration

Settings live in `.codanna/settings.toml`:
- Semantic search model configuration
- Indexing parallelism settings
- File inclusion/exclusion patterns
- Agent guidance message templates

## Claude Integration

This repository includes:
- **codanna-navigator** sub-agent (`.claude/agents/`) for code exploration
- Custom slash commands `/find` and `/deps` for guided workflows
- Pre-built MCP configuration examples
- Comprehensive tool documentation

The system is designed to provide "X-ray vision" into codebases, eliminating the need for grep-and-hope iterations in AI-assisted development.