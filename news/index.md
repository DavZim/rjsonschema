# Changelog

## rjsonschema 0.1.2

- Do not regenerate R wrappers during Windows installation, fixing the
  CRAN Windows build failure (`os error 193` when running the `document`
  binary) for CRAN.

## rjsonschema 0.1.1

- Update Rust dependencies to extendr-api 0.9.0, jsonschema 0.26.1, and
  serde_json 1.0.157.
- Update socket2 to 0.6.7 to fix compilation on Windows GNU targets.
- Update rextendr scaffolding to 0.5.0 and require R 4.2.0 and Rust 1.71
  or newer.
- Resolve transitive Rust dependencies for Rust 1.71 and retain a Cargo
  1.71-compatible lockfile.

## rjsonschema 0.1.0

- basic functionality
- GH actions
- website
