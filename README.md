# jskim

Scan JSON instead of wasting time and resources parsing it.

- jawn: async, but built around ASTs.
- jsoniter-scala: zero-AST and fast, but synchronous.
- fs2-data-json: async and zero-AST, but built as a parser with heavy token allocations.
- jackson: async and zero-AST with lazy decoding, but low-level and validates every skipped token.
  
> jskim: async, zero-AST, selective JSON scanner with a simple declarative API powered by eo optics

## Built with
- Scala 3
- eo (bringing Cats)

## Compatible with
- fs2
- kyo (todo)
