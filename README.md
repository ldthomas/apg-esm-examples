# Examples of Using @ldthomas/apg-esm

[`@ldthomas/apg-esm`](https://github.com/ldthomas/apg-esm) is an ABNF Parser Generator (APG) written in strictly typed TypeScript.

`apg-esm-examples` is a collection of examples demonstrating how to use `@ldthomas/apg-esm` to generate and use parsers. The examples are intended for both JavaScript and TypeScript developers.

All examples have been updated to use the latest npm package, `@ldthomas/apg-esm`.

## The Examples

The examples provide simple, practical demonstrations of the major features and capabilities of `@ldthomas/apg-esm`.

JavaScript examples are located in the `JavaScript` directory. Each JavaScript example has a corresponding TypeScript version in the `TypeScript` directory.

### Basic Examples

The basic examples demonstrate the fundamental steps involved in generating a grammar, creating a parser, and parsing an input string.

- `fixed.js` / `fixed.ts` — Using a pre-generated Grammar class.
- `single.js` / `single.ts` — Generating an in-memory Grammar object from an `Api` object using a single operation.
- `separate.js` / `separate.ts` — Generating an in-memory Grammar object from an `Api` object using its separate operations.

### Advanced Examples

- `ast.js` / `ast.ts` — Demonstrates a situation where parser translation fails and AST translation is required. Includes examples of writing and using both Parser and AST callback functions.
- `lookAhead.js` / `lookAhead.ts` — Demonstrates the look-ahead operators `&` (and) and `!` (not).
- `stats.js` / `stats.ts` — Demonstrates the collection and display of parser node-hit statistics.
- `trace.js` / `trace.ts` — Demonstrates parser tracing through the operator parse tree. Tracing is an important debugging tool, particularly when working with look-ahead operators.
- `traceSabnf.js` / `traceSabnf.ts` — Demonstrates an alternative tracing method provided by `@ldthomas/apg-esm`, which traces parsing activity against the original SABNF grammar text rather than the operator parse tree.
- `udt.js` / `udt.ts` — Demonstrates the use of User-Defined Terminals (UDTs): handwritten code snippets for recognizing phrases, including those that can match an empty phrase and those that cannot.

## Testing

Rather than relying on a conventional unit-test suite, two scripts are provided to regenerate the example grammars and run all of the examples.

- `regen.sh` — Regenerates a Grammar class for each of the SABNF grammar files in the repository.
- `runex.sh` — Runs all of the examples.

After running the examples, inspect the output to verify that no errors have occurred.

A typical test workflow is:

```bash
bash regen.sh
npm run build
rm /tmp/runex
bash runex.sh > /tmp/runex
less /tmp/runex
```
