# Validates a JSON schema against the JSON schema specification

Sources for the schema definitions can be found here:

- <https://json-schema.org/draft/2020-12/schema>

- <https://json-schema.org/draft/2019-09/schema>

- <https://json-schema.org/draft-07/hyper-schema>

- <https://json-schema.org/draft-06/hyper-schema>

- <https://json-schema.org/draft-04/hyper-schema>

## Usage

``` r
validate_schema(
  schema,
  version = c("draft202012", "draft201909", "draft07", "draft06", "draft04"),
  ...
)
```

## Arguments

- schema:

  A JSON schema

- version:

  The version of the JSON schema specification to use

- ...:

  Additional arguments passed to
  [`validate()`](https://davzim.github.io/rjsonschema/reference/validate.md)

## Value

TRUE if the schema is valid, FALSE otherwise

## See also

[`validate()`](https://davzim.github.io/rjsonschema/reference/validate.md)

## Examples

``` r
validate_schema(schema = '{"type": "string"}', version = "draft202012")
#> [1] TRUE
```
