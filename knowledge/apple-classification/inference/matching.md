# Apple Variety Matching

For each candidate variety, compare every observed attribute with the variety's typical value. Attributes that were not observed are ignored; they never count for or against a variety.

- **match**: at least one attribute was observed, and every observed attribute equals the variety's typical value. Observing only some of the four attributes is enough for `match`.
- **no-match**: at least one observed attribute differs from the variety's typical value.
- **unknown**: use only when no attribute was observed at all. Do not use `unknown` because some attributes are missing or because the evidence feels thin.

Every variety must be returned, with its result and a short reason.

Attribute values are drawn from the `Apple` type in the domain schema.
