---
name: coding-best-practices
description: Language-agnostic coding standards and hard limits (max 3 returns and max 1 if/else construct per function). Use when writing, reviewing, or refactoring code in any language, or when enforcing team code standards.
---

# Coding Best Practices

Language-agnostic fundamentals and team best practices, all rules below apply to any language.

## Hard limits (non-negotiable)

- **Max 3 `return` statements per function.** If you need more, extract a helper or restructure.
- **Max 1 `if/else` paired construct per function.** Plain guard `if` statements without `else` are allowed, but every function must stay within the 3-return budget.
- If a function exceeds either limit, split it into smaller focused functions rather than adding suppressors/comments.

## Types and documentation

- Type everything explicitly: parameters, return types, properties, and variables where the language supports it.
- Annotate nothing-returning functions with the explicit unit/void type.
- Prefer short nullable notation (`?Type`) over a union with null (`Type|null`), when available.
- Use real type declarations instead of docblock-described types; reserve docblocks for generics, constraints, or non-obvious parameter/return semantics.
- Don't add `final`/sealed modifiers by default; only restrict extensibility when there is a concrete reason.
- Keep docblocks simple and accurate; update them when signatures change.

## Naming, declarations, and diffs

- Follow consistent naming conventions: enum cases in camelCase (or idiomatic case style for the language), URLs/routes in kebab-case.
- Use route/handler tuple notation (`route(path, [Controller, 'method'])`) instead of magic action strings where the framework supports it.
- One declaration per line for traits/imports/constructor parameters — makes diffs clean when adding or removing items.
- Use constructor property promotion/injection when available; place each promoted parameter on its own line with a trailing comma.
- Apply each trait/mixin with its own statement, one per line.

## Control flow

- Always use curly braces for blocks, even single statements.
- **Unhappy path first, happy path last.** Validate and fail early with guard clauses; the success path should sit unindented at the end of the function.
- **Avoid `else`.** Use early returns or ternaries instead (respecting the 1 `if/else` hard limit; the single allowed `if/else` should be deliberate).
- Aggregate compound conditions (`a && b && c`) instead of nesting `if`s.
- Use null-coalescing/default fallbacks instead of explicit presence checks where possible.
- Ternaries: keep on one line only if very short; otherwise put each branch on its own line.
- Prefer declarative pipelines (`filter`/`map`/`each`/`collect` equivalents) over manual loops for iteration and transformation.

## Strings, validation, and data access

- Prefer string interpolation over concatenation or `sprintf`-style formatting when it stays readable.
- Add blank lines between logical statements ("let statements breathe"), except for tight sequences of equivalent single-line operations.
- Define validation/config rules as arrays (one rule per entry), not pipe-delimited or string-concatenated rules.
- Access nested data safely with a default value (`get-in`/`data_get` style) instead of chains of checks.
- Merge defaults via spread/merge operations rather than manual key-by-key conditionals.

## Review checklist / anti-patterns

- More than 3 returns or more than 1 `if/else` construct in a function → extract helpers.
- Deeply nested conditionals → guard clauses / combined conditions.
- Long functions with multiple responsibilities → split into focused units.
- Magic numbers/strings → named constants or config.
- Hidden side effects in getters/queries → make effects explicit.
- Duplicated logic across branches → unify.
- Missing error handling on the unhappy path → handle/throw early.
- Missing or stale type annotations/docs → update.
- Inconsistent formatting/spacing → apply language formatter and blank-line rhythm.
