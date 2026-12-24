# Roadmap

Work not yet done. An entry is deleted once it is.

## Squash by embedding

`squash.go` marshals an embedded type and the fields beside it one by one and
joins the two objects as text. A struct that embeds the *shadow* type does
this by itself, as `struct { baseRule; Severity string }` does for
`SeverityRule`: encoding/json/v2 writes the fields of `baseRule` by their
`json` tags into the enclosing object. That would do away with `writeMerged`
and most of the file.

## Options of the caller's own

The output is always indented. The marshalers could be exported, or `Marshal`
take options, so a caller can have it compact or combine it with marshalers
of its own.
