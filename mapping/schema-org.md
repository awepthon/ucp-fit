# Mapping to schema.org

`ai.vsize.shopping.fit` does not invent a vocabulary where one exists. schema.org already has a
place for product measurements and body measurements:

- `Product.size` → `SizeSpecification`, with `name` (the size label) and `sizeSystem`.
- `SizeSpecification.hasMeasurement` → `QuantitativeValue`, typed by `valueReference` with a
  member of `WearableMeasurementTypeEnumeration`.
- `BodyMeasurementTypeEnumeration` for measurements of a person.

Google Merchant Center already reads `SizeSpecification` for `size`, `size_system` and
`size_type`. The extension's fields are therefore annotated with `x-schemaorg` in
[`schemas/fit.json`](../schemas/fit.json), saying which schema.org term each field corresponds to,
and how closely.

`status` is one of:

- `exact`: the schema.org term means the same thing.
- `approximate`: a schema.org term exists but needs qualifying (internal vs external, which zone).
  Until a precise term exists, qualify with `additionalProperty`, as in
  [`examples/product-schemaorg.jsonld`](../examples/product-schemaorg.jsonld).
- `missing`: no schema.org term exists.

## Inside the shoe (`internal_dimensions`)

| Field | schema.org term | Status | Gap |
|---|---|---|---|
| `size` | `SizeSpecification` `name` + `sizeSystem` | exact | |
| `functional_length_mm` | `WearableMeasurementLength` | approximate | Not marked internal; no functional vs total |
| `total_length_mm` | `WearableMeasurementLength` | approximate | Not marked internal |
| `ball_width_mm` | `WearableMeasurementWidth` | approximate | No zone; not marked internal |
| `ball_girth_mm` | none | missing | No girth term |
| `instep_girth_mm` | none | missing | No girth term |
| `heel_width_mm` | `WearableMeasurementWidth` | approximate | No zone; not marked internal |
| `toe_height_mm` | `WearableMeasurementHeight` | approximate | No zone; not marked internal |
| `heel_height_mm` | `WearableMeasurementHeight` | exact | |

## The foot (`foot_measurement`)

| Field | schema.org term | Status |
|---|---|---|
| `length_mm` | `BodyMeasurementFoot` | exact |
| `ball_width_mm` | none | missing |
| `ball_girth_mm` | none | missing |
| `instep_girth_mm` | none | missing |
| `heel_width_mm` | none | missing |
| `toe_height_mm` | none | missing |

## A note on `suggestedMeasurement`

`SizeSpecification.suggestedMeasurement` describes the range of bodies a product is meant for
(e.g. foot length 246–253 mm). It is a property of the product, not a carrier for one buyer's
measurements. The buyer's `foot_profile` stays in request context, supplied with consent, and is
never published on the product.

## Proposed additions to schema.org

Footwear fit needs three things schema.org does not yet express:

1. **Inside vs outside.** A shoe's internal and external length differ by the wall and the toe
   allowance. Measurements need a way to say which.
2. **Zone.** Width and girth mean different things at the ball, the instep and the heel.
3. **Girth.** Neither enumeration has a girth term for the foot or the shoe.

A minimal proposal, aligned with ISO 19409 (last), ISO 19410-1 (in-shoe) and ISO 7250 (body):

- `WearableMeasurementTypeEnumeration`: internal length, ball girth, instep girth, ball width,
  heel width, toe height, each defined as an internal dimension of footwear.
- `BodyMeasurementTypeEnumeration`: foot ball width, foot ball girth, foot instep girth,
  foot heel width.

This mapping and the proposal are open for comment in this repository's issues and in
[UCP discussion #1027](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1027).
