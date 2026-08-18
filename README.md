# connector-assets

Static image assets used while developing and testing Hevo connectors.

Referenced from connector `metadata.yaml` (`logo_url` / `dark_mode_logo_url`) via
`raw.githubusercontent.com` when the corresponding asset is not yet available on
Hevo's CDN. These are development/test URLs — a shipped connector should point at
the Hevo CDN instead.

## customer-io

| File | Size | Use |
|---|---|---|
| `customer-io/customerio.png` | 400x400 | Connector tile (light + dark: the glyph carries its own dark background) |
| `customer-io/customerio-wordmark.png` | 820x110 | Full wordmark, transparent background (light backgrounds only) |
| `customer-io/customerio-wordmark.svg` | vector | Wordmark, `fill="currentColor"` |

Logos are the trademarks of their respective owners and are used here only to
identify the integration.
