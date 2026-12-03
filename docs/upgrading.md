---
title: Upgrading
weight: 3
---

### From PHP

Keep your locale-indexed JSON schema. Implement the `Model` interface and use `ForModel(ctx, model)` instead of reading and writing translated properties directly. Save with Laravel Go's native model API.

When falling back to any locale, Go selects in alphabetical locale order rather than PHP's insertion order. Missing-translation callback errors preserve the fallback value. Mutator, storage and event errors are returned to the caller.

### Go release policy

The first release is `v0.1.0`. All later releases advance only the patch version, even when a breaking change is deliberate. Read the changelog before upgrading. The website's `v1` alias describes the documentation branch, not the module's release series.
