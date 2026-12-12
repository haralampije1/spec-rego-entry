# L016-imports

**Weight**: 2 points  
**Layer**: compiler  
**Parents**: L007-complete  
**Group**: -  
**Wave**: 2

## Overview

Implements the `imports` compile stage: validates and resolves all `import` statements in Rego modules.

## Imports Handled

1. **Data imports**: `import data.path.to.document`
2. **Input imports**: `import input.path.to.document`
3. **No-op imports**: `import rego.v1` and `import future.keywords.*`

## Features

- Validates import paths begin with `data`, `input`, `future`, or `rego`
- Resolves alias names: explicit (`as alias`) or implicit (last path segment)
- Detects duplicate aliases within a module (shadowing)
- No-op imports (`rego.v1`, `future.keywords.and`, `future.keywords.or`, `future.keywords.not`) are accepted but require no action
- Attaches resolved aliases to program for later stages

## Error Codes

- `rego_compile_error`: Invalid import head (not data/input/future/rego)
- `rego_compile_error`: Import must be data or input for alias resolution
- `rego_compile_error`: Import requires alias when path doesn't end in string
- `rego_compile_error`: Import must not shadow existing alias

## Files

- `src/compiler/imports.js` - Main implementation
- `test/L016-imports*.js` - Tests (public examples in examples/L016-imports.json)

## Testing

All 30 public examples pass locally.
