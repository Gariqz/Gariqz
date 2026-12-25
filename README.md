<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-dark.svg" alt="Gariqz — Ghassan Ariq. Systems, AI, and full-stack engineering at PT. Vatou Group International." width="100%">
</picture>

# Ghassan Ariq · Gariqz

**Software Engineering Student · Head of R&D at PT. Vatou Group International**

I build native desktop tools, AI orchestration systems, and full-stack web applications—and lead R&D at **PT. Vatou Group International**, overseeing technical infrastructure and interactive livestream systems.

[Flagship systems](#flagship-systems) · [Selected projects](#selected-projects) · [Technologies](#technologies) · [GitHub activity](#github-activity) · [Experience](#experience) · [Contact](#contact)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/focus-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/focus-light.svg">
  <img src="assets/focus-dark.svg" alt="Four engineering pillars: Native Desktop & Systems, AI & Agent Tooling, Full-Stack Web & Mobile, and Research & Live Operations." width="100%">
</picture>

---

## Flagship systems

Production-minded software focused on low-overhead native runtimes, multi-provider AI orchestration, and deterministic local state.

### Orbis

**Local-first AI workspace, on desktop and mobile.** A Tauri 2 + Effect-TS desktop shell and native Android companion connecting 15+ AI providers, WhatsApp automation, zero-Docker visual DAG workflows, and encrypted peer relays.

[![Orbis desktop and mobile AI workspace interface preview.](assets/orbis-hero.webp)](https://gariqz.github.io/Orbis)

`Tauri` `Rust` `Effect-TS` `React` `Kotlin` `SQLite` `MCP`

[Live site](https://gariqz.github.io/Orbis) · [Technical paper](https://gariqz.github.io/Orbis/paper) · [Explore source](https://github.com/Gariqz/Orbis)

<details>
<summary><strong>Architecture & empirical benchmarks</strong></summary>

- **Footprint & startup:** Measured **68.5 MiB** idle memory footprint, **0 MiB** when auto-unloaded to the system tray, and an **812 ms** median server cold start.
- **Orbis Turbo & DAG studio:** High-throughput inference routing paired with a zero-Docker visual DAG workflow editor.
- **Automation & channels:** Built-in WhatsApp AI bot, **SkillForge** capability authoring, lazy TLS email integration, and hands-free voice mode.
- **Further reading:** [Orbis overview](https://gariqz.github.io/Orbis) · [Orbis paper](https://gariqz.github.io/Orbis/paper)

</details>

### Skive

**Zero-WARP native AI notch and menu-bar workspace.** Built directly on Win32 GDI/DirectWrite and SwiftUI `NSPanel` with no browser runtime overhead, an inline stdio MCP guard, and multi-provider routing.

<p align="center">
  <a href="https://skive-app.pages.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/skive-dark.webp">
      <source media="(prefers-color-scheme: light)" srcset="assets/skive-light.webp">
      <img src="assets/skive-dark.webp" alt="Skive native notch overlay displaying prompt input, Active Agent Guard status, and provider routing." width="380">
    </picture>
  </a>
</p>

`Swift` `C++` `Rust` `MCP`

[Live site](https://skive-app.pages.dev) · [Explore source](https://github.com/Gariqz/skive)

<details>
<summary><strong>Zero-WARP native architecture & Active Agent Guard</strong></summary>

- **Native surfaces:** **0.79 MB** Win32 GDI/DirectWrite notch on Windows and a SwiftUI `NSPanel` overlay on macOS—zero Electron or WebView shell.
- **Providers & routing:** Connects **15 AI providers** through a **Best Pool** routing advisor that picks models based on latency and availability.
- **Active Agent Guard & vault:** Inspects stdio **MCP** tool calls inline and stores credentials in OS-native vaults (**DPAPI** on Windows, **Keychain** on macOS).
- **Release & docs:** [skive-app.pages.dev](https://skive-app.pages.dev)

</details>

### TalentGage

**West Java regional labor analytics & AI workspace.** Multi-runtime desktop and web explorer analyzing BPS labor indicators across all 27 West Java regencies and cities.

`React` `TypeScript` `Rust` `Axum` `SQLite` `R`

[Explore source](https://github.com/Gariqz/talentgage)

<details>
<summary><strong>Multi-runtime architecture — React, Rust Axum & R</strong></summary>

- **Regional coverage:** Explores structured BPS labor-market indicators across all **27 West Java regencies and cities**.
- **Embedded Rust backend:** Local **Axum** server backed by **SQLite** in WAL mode for responsive analytical queries without external database services.
- **Statistical & AI layers:** Pairs an **R** statistical engine for empirical modeling with a multi-provider AI hub for natural-language queries.

</details>

---

## Selected projects

Full-stack web applications, interactive 3D experiences, and agency systems. Open each project's engineering notes for implementation details.

### Shalvariq Photobooth

**From webcam to keepsake.** A photobooth application combining timed captures, photo review, frame selection, and a customizable 3D keychain preview.

[![Shalvariq's public frame customizer interface.](assets/shalvariq-photobooth.webp)](https://shalvariq-photobooth.vercel.app/custom)

`Next.js` `TypeScript` `React Three Fiber` `Three.js` `Zustand` `Supabase`

[Open custom-frame portal](https://shalvariq-photobooth.vercel.app/custom) · [Explore source](https://github.com/Gariqz/shalvariq-photobooth)

<details>
<summary><strong>Engineering notes — camera, state, and 3D</strong></summary>

- Independently built the application.
- Webcam capture with a countdown, review, and retake flow.
- Shared session state using Zustand.
- Three.js / React Three Fiber keychain preview with shape, color, and attachment choices.
- The linked public page accepts custom-frame uploads and offers checkout; it is not a free demo of the complete on-site photobooth flow.

</details>

### Drovic / Zenith Community

**A home for a livestream community.** Team pages, visual archives, leaderboards, and downloadable community assets in one web experience.

[![Zenith Community homepage showing its navigation, community introduction, and TikTok links.](assets/zenith-community.webp)](https://zenith-community.vercel.app/)

`Next.js` `React` `TypeScript` `Supabase` `Framer Motion` `Lenis`

[Visit website](https://zenith-community.vercel.app/) · [Explore source](https://github.com/Gariqz/drovic-team-website)

<details>
<summary><strong>Engineering notes — community content meets motion</strong></summary>

- Independently built the community website.
- Gallery content fetched from Supabase, with TikTok embeds and modal previews.
- Dedicated routes for the team, gallery, leaderboards, and assets.
- Framer Motion and Lenis support animated transitions and scrolling.

</details>

### Vermillion ERP

**Agency operations, connected.** A Next.js and Supabase implementation bringing host reporting, HR workflows, and finance into one application.

I independently developed the Next.js / Supabase rebuild. The repository is a fork of [Viserys89/vermillionerp](https://github.com/Viserys89/vermillionerp); the original project and its contributors remain credited.

`Next.js` `React` `TypeScript` `Supabase` `Tailwind CSS`

[Explore source](https://github.com/Gariqz/vermillionerp/tree/main/vermillion-erp-next) · [Business workflows](https://github.com/Gariqz/vermillionerp/blob/main/FLOW.md)

<details>
<summary><strong>Engineering notes — rebuilding an agency workflow</strong></summary>

- Rebuilt the application using Next.js and Supabase, following the original Laravel / React workflow.
- Separate application areas for hosts, HR, and finance.
- Source includes host reports, leave requests, complaints, facility requests, and earnings screens.
- Public demo is not currently linked. Operational screenshots and private agency data are intentionally excluded.

</details>

<details>
<summary><strong>More shipped experiments — Powerless Generator, Steam Clone & Offline Kiosk PWA</strong></summary>

[![Powerless Generator interface with its name-based scanner and calculation control.](assets/powerless-generator.webp)](https://powerless-generator.vercel.app/)

- **[Powerless Generator](https://github.com/Gariqz/Powerless-Generator)** ([Live demo](https://powerless-generator.vercel.app/)) — Next.js, TypeScript, and Framer Motion entertainment experience with name-based animated results for creator communities (not a real-world assessment tool).
- **[GameSpot / Steam Clone](https://github.com/Gariqz/steam-clone)** — Steam-inspired desktop application built with Java, JavaFX, Maven, and MySQL.
- **[SIS Assaidiyyah Kiosk Demo](https://github.com/Gariqz/sis-assaidiyyah-kiosk-demo)** — Offline-first PWA kiosk interface designed for resilient touch-screen workflows.

</details>

---

## Technologies

Systems, native runtimes, web interfaces, and data tools used across shipped projects and experiments—not a proficiency ranking.

**Languages**

<p>
  <a href="https://www.typescriptlang.org/"><img src="assets/tech-typescript.svg" alt="TypeScript" height="28"></a>
  <a href="https://www.rust-lang.org/"><img src="assets/tech-rust.svg" alt="Rust" height="28"></a>
  <a href="https://www.swift.org/"><img src="assets/tech-swift.svg" alt="Swift" height="28"></a>
  <a href="https://kotlinlang.org/"><img src="assets/tech-kotlin.svg" alt="Kotlin" height="28"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="assets/tech-javascript.svg" alt="JavaScript" height="28"></a>
  <a href="https://www.python.org/"><img src="assets/tech-python.svg" alt="Python" height="28"></a>
  <a href="https://dev.java/"><img src="assets/tech-java.svg" alt="Java" height="28"></a>
  <a href="https://isocpp.org/"><img src="assets/tech-cplusplus.svg" alt="C++" height="28"></a>
  <a href="https://www.r-project.org/"><img src="assets/tech-r.svg" alt="R" height="28"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="assets/tech-html5.svg" alt="HTML5" height="28"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="assets/tech-css.svg" alt="CSS" height="28"></a>
</p>

**Systems, native & AI**

<p>
  <a href="https://tauri.app/"><img src="assets/tech-tauri.svg" alt="Tauri" height="28"></a>
  <a href="https://www.electronjs.org/"><img src="assets/tech-electron.svg" alt="Electron" height="28"></a>
  <a href="https://effect.website/"><img src="assets/tech-effect.svg" alt="Effect-TS" height="28"></a>
  <a href="https://github.com/tokio-rs/axum"><img src="assets/tech-axum.svg" alt="Axum" height="28"></a>
  <a href="https://modelcontextprotocol.io/"><img src="assets/tech-mcp.svg" alt="MCP" height="28"></a>
  <a href="https://nodejs.org/"><img src="assets/tech-nodejs.svg" alt="Node.js" height="28"></a>
  <a href="https://openjfx.io/"><img src="assets/tech-javafx.svg" alt="JavaFX" height="28"></a>
  <a href="https://maven.apache.org/"><img src="assets/tech-maven.svg" alt="Maven" height="28"></a>
  <a href="https://playwright.dev/"><img src="assets/tech-playwright.svg" alt="Playwright" height="28"></a>
</p>

**Web, mobile & motion**

<p>
  <a href="https://react.dev/"><img src="assets/tech-react.svg" alt="React" height="28"></a>
  <a href="https://nextjs.org/"><img src="assets/tech-nextjs.svg" alt="Next.js" height="28"></a>
  <a href="https://astro.build/"><img src="assets/tech-astro.svg" alt="Astro" height="28"></a>
  <a href="https://reactnative.dev/"><img src="assets/tech-react-native.svg" alt="React Native" height="28"></a>
  <a href="https://tailwindcss.com/"><img src="assets/tech-tailwind-css.svg" alt="Tailwind CSS" height="28"></a>
  <a href="https://www.heroui.com/"><img src="assets/tech-heroui.svg" alt="HeroUI" height="28"></a>
  <a href="https://motion.dev/"><img src="assets/tech-framer-motion.svg" alt="Framer Motion" height="28"></a>
  <a href="https://gsap.com/"><img src="assets/tech-gsap.svg" alt="GSAP" height="28"></a>
  <a href="https://lenis.darkroom.engineering/"><img src="assets/tech-lenis.svg" alt="Lenis" height="28"></a>
  <a href="https://threejs.org/"><img src="assets/tech-threejs.svg" alt="Three.js" height="28"></a>
  <a href="https://r3f.docs.pmnd.rs/"><img src="assets/tech-react-three-fiber.svg" alt="React Three Fiber" height="28"></a>
  <a href="https://zustand.docs.pmnd.rs/"><img src="assets/tech-zustand.svg" alt="Zustand" height="28"></a>
</p>

**Backend & data**

<p>
  <a href="https://hono.dev/"><img src="assets/tech-hono.svg" alt="Hono" height="28"></a>
  <a href="https://supabase.com/"><img src="assets/tech-supabase.svg" alt="Supabase" height="28"></a>
  <a href="https://www.postgresql.org/"><img src="assets/tech-postgresql.svg" alt="PostgreSQL" height="28"></a>
  <a href="https://www.sqlite.org/"><img src="assets/tech-sqlite.svg" alt="SQLite" height="28"></a>
</p>

**Tooling & cloud**

<p>
  <a href="https://vite.dev/"><img src="assets/tech-vite.svg" alt="Vite" height="28"></a>
  <a href="https://git-scm.com/"><img src="assets/tech-git.svg" alt="Git" height="28"></a>
  <a href="https://eslint.org/"><img src="assets/tech-eslint.svg" alt="ESLint" height="28"></a>
  <a href="https://github.com/features/actions"><img src="assets/tech-github-actions.svg" alt="GitHub Actions" height="28"></a>
  <a href="https://www.cloudflare.com/"><img src="assets/tech-cloudflare.svg" alt="Cloudflare" height="28"></a>
  <a href="https://vercel.com/"><img src="assets/tech-vercel.svg" alt="Vercel" height="28"></a>
  <a href="https://tailscale.com/"><img src="assets/tech-tailscale.svg" alt="Tailscale" height="28"></a>
  <a href="https://www.figma.com/"><img src="assets/tech-figma.svg" alt="Figma" height="28"></a>
</p>

<details>
<summary><strong>More libraries across my repositories</strong></summary>

Radix UI · Base UI · TanStack Router · Vitest · Chart.js · PrimeReact · Sass · PostCSS

These appear across project manifests, forks, and templates; project exposure is not a claim of independent expertise in every library.

</details>

---

## GitHub activity

A year of building, in green. Real contribution data—not a skill score or a count of every local commit.

<a href="https://github.com/Gariqz?tab=overview">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/activity-light.svg">
    <img src="assets/activity-dark.svg" alt="Gariqz's contribution calendar with contribution, commit, pull request, and issue totals. The graphic includes its reporting period and update time." width="100%">
  </picture>
</a>

[Explore contribution history](https://github.com/Gariqz?tab=overview) · [How this updates](assets/README.md)

<sub>Snapshot of GitHub-reported contributions. Counts follow GitHub's eligibility and visibility rules; no private repository names or work details are published.</sub>

---

## Experience

### Head of R&D at PT. Vatou Group International

**September 2025–Present**

- Lead research and development at **PT. Vatou Group International**, building interactive livestreaming systems and internal engineering tooling.
- Architect desktop, web, and AI-assisted applications that support live studio operations.
- Oversee technical reliability, automation pipelines, and R&D prototypes across production environments.

Alongside my role at **PT. Vatou Group International**, I'm studying **Software Engineering**—connecting systems fundamentals with the software I ship.

---

## Contact

Interested in native systems, AI tooling, or full-stack engineering?

**[Email me](mailto:ghassanariq7@gmail.com)** · [Browse all repositories](https://github.com/Gariqz?tab=repositories)

<sub>Built around real projects. Always learning, always building.</sub>
