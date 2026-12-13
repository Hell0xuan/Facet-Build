# Facet-Build

Private build repository. `Facet-source.zip.b64` is the Facet source
archive (base64-encoded so it can be pushed as text); the GitHub Actions
workflow decodes it, builds an unsigned IPA on macOS, and uploads it as
an artifact.
