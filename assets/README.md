# Profile artwork

Screenshots show public pages without submitting forms, uploading files, or accessing private accounts. Initial captures were taken on 2026-11-23, with flagship artwork, focus banners, header updates, and expanded technology badges added on 2026-12-25.

| File | Source | Updated |
| --- | --- | --- |
| `orbis-hero.webp` | https://gariqz.github.io/Orbis | 2026-12-25 |
| `skive-dark.webp` | https://skive-app.pages.dev | 2026-12-25 |
| `skive-light.webp` | https://skive-app.pages.dev | 2026-12-25 |
| `zenith-community.webp` | https://zenith-community.vercel.app/ | 2026-11-23 |
| `shalvariq-photobooth.webp` | https://shalvariq-photobooth.vercel.app/custom | 2026-11-23 |
| `powerless-generator.webp` | https://powerless-generator.vercel.app/ | 2026-11-23 |

`header-dark.svg`, `header-light.svg`, `focus-dark.svg`, and `focus-light.svg` are original vector artwork for this profile. On 2026-12-25, `header-dark.svg` and `header-light.svg` were updated for **PT. Vatou Group International**, and `focus-dark.svg` / `focus-light.svg` were added for the 4-pillar engineering strip. Their decorative traces respect `prefers-reduced-motion` where supported and remain visible when animation is unavailable.

The Powerless screenshot reproduces the site's entertainment UI, including its satirical wording; it is not evidence of institutional endorsement. The Shalvariq page is a custom-frame order portal with checkout, not a free full-app demo.

No ERP screenshots are included because public deployment was unavailable and operational images may contain personal or agency data.

## Technology badges

44 locally stored `tech-*.svg` Shields.io badges using Simple Icons where available (29 fetched on 2026-11-23, plus 15 added on 2026-12-25). Each badge names its technology and links to its documentation in the profile. Logos are embedded as SVG data URIs; rendering needs no live badge service.

- **2026-11-23 initial set (29):** `tech-cplusplus.svg`, `tech-css.svg`, `tech-electron.svg`, `tech-eslint.svg`, `tech-figma.svg`, `tech-framer-motion.svg`, `tech-git.svg`, `tech-heroui.svg`, `tech-hono.svg`, `tech-html5.svg`, `tech-java.svg`, `tech-javafx.svg`, `tech-javascript.svg`, `tech-lenis.svg`, `tech-maven.svg`, `tech-nextjs.svg`, `tech-python.svg`, `tech-react-three-fiber.svg`, `tech-react.svg`, `tech-rust.svg`, `tech-supabase.svg`, `tech-tailscale.svg`, `tech-tailwind-css.svg`, `tech-tauri.svg`, `tech-threejs.svg`, `tech-typescript.svg`, `tech-vercel.svg`, `tech-vite.svg`, `tech-zustand.svg`. Java includes the Devicon Java logo from `devicons/devicon@v2.17.0`; JavaFX, Zustand, and Lenis use text badges where this source did not provide a logo.
- **2026-12-25 expansion (15):** `tech-swift.svg`, `tech-kotlin.svg`, `tech-r.svg`, `tech-postgresql.svg`, `tech-sqlite.svg`, `tech-effect.svg`, `tech-axum.svg`, `tech-mcp.svg`, `tech-astro.svg`, `tech-react-native.svg`, `tech-gsap.svg`, `tech-nodejs.svg`, `tech-playwright.svg`, `tech-cloudflare.svg`, `tech-github-actions.svg`.

Core tools reflect observed project sources, manifests, and the profile owner's stated experience; earlier fork and template dependencies are listed separately.

## Contribution activity

`activity-dark.svg` and `activity-light.svg` are generated from GitHub's GraphQL contribution calendar, with the reporting period and UTC update timestamp embedded in each image. This is a contribution tracker, not a raw count of all commits. Counts depend on GitHub's contribution eligibility and the token's visibility; private repository names and details are not included.

`.github/workflows/activity.yml` refreshes the images daily and can be run manually once published to the default branch with Actions enabled. Until then these are locally generated snapshots. Failed data fetches preserve existing images. The animation is a decorative scanning effect, not an interactive game and not fabricated contributions.

Validation: `python3 tests/check_profile.py` and `python3 tests/check_activity.py`. GitHub's Markdown API is used for the local preview; published image-proxy rendering and scheduled Actions still need verification after push.
