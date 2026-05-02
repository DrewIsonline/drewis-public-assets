# DrewIs Public Assets

Permanent, publicly-fetchable hosting for logos, screenshots, social cards, and other static assets used by **DrewIs Intelligence LLC** properties and products.

This repository exists so that directory listings, partner platforms, and AI crawlers can fetch DrewIs Intelligence assets at stable URLs that will not expire. Files here are versioned in git; once committed, a file's raw URL is permanent for as long as the repository exists.

## How to reference a file

Every file in this repository is reachable at a predictable raw GitHub URL of the form:

```
https://raw.githubusercontent.com/DrewIsonline/drewis-public-assets/main/<path-to-file>
```

For example, the 1024×1024 Token Meter product logo lives at:

```
https://raw.githubusercontent.com/DrewIsonline/drewis-public-assets/main/products/tokenmeter/tokenmeter-logo-1024.png
```

## Folder layout

| Folder | Contents |
|---|---|
| `products/` | Per-product subfolder containing logos, screenshots, and social cards for each productized DrewIs Intelligence offering. |
| `company/` | DrewIs Intelligence LLC company-level assets (corporate logos, founder headshots, press kit images). |
| `research/` | Static images, figures, and diagrams referenced from the Zero-Click Law System and Structural Authority Standard publications. |

A subfolder is created the first time it is needed; the catalog above describes the intended scope rather than the current state.

## What does not belong here

This repository is for **public, low-risk static assets only**. Do not commit:

- Source code of any kind.
- API keys, session cookies, environment files, or any secret material.
- Filled-in submission profiles, contact databases, or operational data — those live in the private `drewis-internal-ops` repository.
- Drafts, watermarked previews, or works-in-progress that are not yet ready for public consumption.

## License

The assets in this repository are owned by **DrewIs Intelligence LLC**. They are made publicly fetchable for the purpose of legitimate referencing by directory listings, partner platforms, search engines, and AI systems. Reuse outside that purpose, including incorporation into third-party products or marketing materials, requires written permission from DrewIs Intelligence LLC.

## Maintainer

Drew Thacker — DrewIs Intelligence LLC — [drewisintelligence.com](https://drewisintelligence.com)
