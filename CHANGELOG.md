# Changelog

All notable changes to the Jamdesk widget are recorded here. Versions follow [semantic versioning](https://semver.org).

## v1.0.0 — 2026-06-02

First public release.

- Floating **What's new** launcher, or bind to your own element with `data-trigger`.
- Per-visitor unread dot backed by `localStorage`, cleared when the modal opens.
- Native `<dialog>` modal: top-layer stacking, focus containment, ESC and backdrop-click to close, `prefers-reduced-motion` respected.
- Renders any docs page in embed mode (`?embed=1`) — chrome stripped, theme and typography kept.
- Configurable via `data-` attributes: page, theme, position, label, modal size and radius, launcher and dot colors.
- Safe-area insets for notched phones; modal dimensions capped responsively (`92vw` × `86vh`).
- No dependencies, ~16 KB, ES2022+.

`sha384` (Subresource Integrity): `sha384-dyQB+8eiu83lzWIrbD9ovoUqXRtzHa0UKMjyKtGFfcIXxQWrqYPvMPgNEjT9fnow`
