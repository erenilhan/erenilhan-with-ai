# Changelog

## 2026-10-08

### Changed
- Rewrote the profile page: "What I do" became "On the desk" with concrete project write-ups, and a new "How I work" section.
- Tightened the meta description.

### Fixed
- Site now served from the Vito-managed server (77.42.31.44). The apex A record pointed to a dead origin (49.13.73.122), so only Cloudflare's cached homepage was reachable.
