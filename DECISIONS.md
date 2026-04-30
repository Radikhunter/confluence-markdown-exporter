## 2026-04-30

### Prefer attachment title suffix over generic MIME fallback

When Confluence returns a generic MIME type like `application/octet-stream`, the exporter now uses the suffix from the attachment title if one is present.

Reason:
- `mimetypes.guess_extension("application/octet-stream")` resolves to `.bin`, which breaks exports for text attachments such as `.yaml` and `.md`.
- The original Confluence attachment title is a better source of truth in this case.

Scope:
- This fallback only applies when the MIME-based result is empty or `.bin`.
- Explicit draw.io handling and specific MIME mappings still take precedence.
