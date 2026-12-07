# Changelog

## Draft 2 — 2026-12-07
- Every field annotated with `x-schemaorg`: the corresponding schema.org term and whether the match is exact, approximate or missing.
- New `mapping/schema-org.md`: field-by-field mapping, gaps (internal vs external, zone, girth) and proposed additions to schema.org.
- `internal_dimensions.size`: the size the dimensions describe (label + system), mirroring `SizeSpecification`.
- `internal_dimensions.derivation`: marks values graded from another measured size (`graded_from`, optional `basis`).
- New examples: `variant-graded.json`, `product-schemaorg.jsonld`.
- Examples now use real measurements of a production last (EU 37, anonymised: no brand, model or last identifiers). Assessment and graded examples remain illustrative.
- Open question 4: footwear terms in schema.org and the GS1 Web Vocabulary.

## Draft 1 — 2026-11-03
- First public draft of `ai.vsize.shopping.fit`.
- `internal_dimensions` on catalog variant; `foot_profile` in catalog context; `fit_assessment` on variant.
- Proposed in UCP discussion #1027 (2026-11-02).
