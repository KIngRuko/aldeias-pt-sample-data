# Schema

## Fields

- `dicofre`: official parish code
- `distrito`: top-level unit name used by the project
- `unit_type`: `district` or `island`
- `concelho`: municipality name
- `freguesia`: parish name
- `slug_distrito`: district or island slug
- `slug_concelho`: municipality slug
- `slug_freguesia`: parish slug
- `populacao`: population value available in frontmatter
- `elevacao_m`: elevation in meters when available
- `lat`: latitude in decimal degrees
- `lon`: longitude in decimal degrees
- `archetype`: internal editorial archetype label
- `tier`: internal prominence tier

## Notes

- Empty values are kept empty in CSV and serialized as `null` in JSON when appropriate.
- `distrito` follows the project's top-level routing structure and includes autonomous island units.
- No article body, multilingual content, imagery, or editorial descriptions are included.
