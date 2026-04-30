## 2026-04-30

- Fixed attachment extension detection for generic MIME types such as `application/octet-stream`.
- Exported attachment names now preserve extensions from the original Confluence title for files like `.yaml` and `.md` instead of falling back to `.bin`.
- Added unit coverage for attachment extension resolution, including draw.io special cases.
