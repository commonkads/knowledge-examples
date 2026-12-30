# Apple Variety Matching

For each candidate variety, compare every observed attribute with the variety's typical value.

- **match**: every observed attribute equals the variety's typical value.
- **no-match**: any observed attribute differs from the variety's typical value.
- **unknown**: no attribute was observed, or the observed attributes are not enough to decide.

Every variety must be returned, with its result and a short reason.

Attribute values are drawn from the `Apple` type in the domain schema.
