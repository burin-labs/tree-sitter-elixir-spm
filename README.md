# tree-sitter-elixir-spm

Swift Package Manager wrapper for the [tree-sitter-elixir](https://github.com/elixir-lang/tree-sitter-elixir) grammar.

## Usage

Add this package to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/burin-labs/tree-sitter-elixir-spm.git", from: "0.2.0")
]
```

Then add `TreeSitterElixir` as a dependency of your target.

## License

The vendored grammar and the package wrapper are Apache-2.0 (see [`LICENSE`](LICENSE), from upstream).
The generated parser files in `src/` are MIT; [`NOTICE`](NOTICE), from upstream, lists every holder.
