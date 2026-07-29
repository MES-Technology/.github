# MES Technology Organization Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a premium, English-language GitHub organization profile that communicates MES Technology’s web, custom software, and IoT capabilities to enterprise and technical audiences.

**Architecture:** The profile remains a single GitHub-compatible Markdown document supported by self-contained local SVG assets. Essential copy stays in the README for accessibility and indexing, while SVGs provide restrained enterprise visual framing without external services.

**Tech Stack:** GitHub Flavored Markdown, conservative inline HTML, SVG 1.1, shell-based validation with `xmllint`, `rg`, and Git.

## Global Constraints

- Use only currently verified company information.
- Keep all organization-profile copy in English.
- Use a deep navy/near-black enterprise aesthetic with restrained cyan and emerald accents.
- Do not use emojis, novelty effects, technology-logo walls, exaggerated claims, or third-party dynamic image services.
- Preserve readability in GitHub light and dark themes and at narrow viewport widths.
- Keep essential information as readable HTML or Markdown rather than image-only text.

---

### Task 1: Enterprise Hero Asset

**Files:**
- Create: `profile/assets/enterprise-hero.svg`

**Interfaces:**
- Consumes: MES Technology’s existing cyan/emerald palette and the organization profile’s `profile/assets/` path.
- Produces: A self-contained `viewBox="0 0 1200 420"` SVG referenced by `profile/README.md`.

- [ ] **Step 1: Record the expected structural checks**

Run:

```bash
test ! -e profile/assets/enterprise-hero.svg
```

Expected: exit code `0`, confirming the new asset does not yet exist.

- [ ] **Step 2: Create the hero SVG**

Create `profile/assets/enterprise-hero.svg` with:

- a `1200 × 420` responsive view box;
- a near-black to navy background;
- a subtle perspective grid at low opacity;
- restrained cyan/emerald signal paths and endpoint nodes;
- a compact MES monogram treatment;
- the text “MES TECHNOLOGY”, “DIGITAL SYSTEMS. ENGINEERED WITH PURPOSE.”, and “WEB PLATFORMS / CUSTOM SOFTWARE / IoT SYSTEMS”;
- no animation, filters with extreme glow, external fonts, or external image references;
- accessible `<title>` and `<desc>` elements.

- [ ] **Step 3: Validate the asset**

Run:

```bash
xmllint --noout profile/assets/enterprise-hero.svg
rg -n '<title>|<desc>|MES TECHNOLOGY|DIGITAL SYSTEMS|WEB PLATFORMS' profile/assets/enterprise-hero.svg
```

Expected: `xmllint` exits `0`; `rg` reports all five required content markers.

- [ ] **Step 4: Commit the hero**

```bash
git add profile/assets/enterprise-hero.svg
git commit -m "feat: add enterprise organization hero"
```

Expected: one new SVG is committed.

---

### Task 2: AirSense Telemetry Asset

**Files:**
- Create: `profile/assets/airsense-telemetry.svg`
- Modify: `profile/assets/divider.svg`

**Interfaces:**
- Consumes: The visual tokens established by `profile/assets/enterprise-hero.svg`.
- Produces: A compact telemetry illustration and a quieter reusable divider for `profile/README.md`.

- [ ] **Step 1: Record the expected initial state**

Run:

```bash
test ! -e profile/assets/airsense-telemetry.svg
rg -n 'filter id="lineGlow"' profile/assets/divider.svg
```

Expected: both commands exit `0`; the telemetry asset is absent and the current divider still uses a glow filter.

- [ ] **Step 2: Create the AirSense telemetry SVG**

Create `profile/assets/airsense-telemetry.svg` with:

- a `1200 × 220` responsive view box;
- the title “AirSense telemetry overview” and a descriptive `<desc>`;
- four visually connected stages labeled `SENSORS`, `STREAM`, `PROCESS`, and `VISUALIZE`;
- captions `Environmental input`, `Real-time data`, `Alerts & signals`, and `Operational view`;
- static signal lines, restrained cyan/emerald accents, and no external dependencies.

- [ ] **Step 3: Simplify the divider**

Update `profile/assets/divider.svg` to use a single one-pixel cyan-to-emerald gradient line with faded ends. Remove the glow filter so the divider stays crisp in both GitHub themes.

- [ ] **Step 4: Validate both assets**

Run:

```bash
xmllint --noout profile/assets/airsense-telemetry.svg
xmllint --noout profile/assets/divider.svg
rg -n 'SENSORS|STREAM|PROCESS|VISUALIZE|Environmental input|Real-time data|Alerts &amp; signals|Operational view' profile/assets/airsense-telemetry.svg
! rg -n '<animate|https://|xlink:href|lineGlow' profile/assets/airsense-telemetry.svg profile/assets/divider.svg
```

Expected: XML parsing succeeds, every telemetry marker is found, and the dependency/animation scan returns no matches.

- [ ] **Step 5: Commit the supporting graphics**

```bash
git add profile/assets/airsense-telemetry.svg profile/assets/divider.svg
git commit -m "feat: add restrained telemetry visuals"
```

Expected: the new telemetry asset and revised divider are committed together.

---

### Task 3: Organization Profile Content and Layout

**Files:**
- Modify: `profile/README.md`

**Interfaces:**
- Consumes: `./assets/enterprise-hero.svg`, `./assets/airsense-telemetry.svg`, and `./assets/divider.svg`.
- Produces: The public GitHub organization profile rendered from `profile/README.md`.

- [ ] **Step 1: Capture the current content markers**

Run:

```bash
rg -n 'WHAT WE BUILD|WHY MES TECHNOLOGY|banner.png|shields.io' profile/README.md
```

Expected: the old section headings, raster banner, and external badge URLs are reported.

- [ ] **Step 2: Replace the README with the approved editorial structure**

Write the following content hierarchy:

```markdown
<p align="center">
  <img src="./assets/enterprise-hero.svg" alt="MES Technology — digital systems engineered with purpose" width="100%" />
</p>

<p align="center">
  <a href="https://mestechnology.com"><strong>mestechnology.com</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:info@mestechnology.com"><strong>info@mestechnology.com</strong></a>
</p>

<p align="center">
  We design and build focused digital systems for organizations that value clarity, performance, and long-term reliability.
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Capabilities

| WEB PLATFORMS | CUSTOM SOFTWARE | IoT MONITORING |
| :--- | :--- | :--- |
| Responsive applications and sector-specific digital experiences built around real business workflows. | Full-stack systems, modern frontend architecture, scalable backend services, and cloud deployment. | Connected sensing, real-time data visibility, telemetry processing, and operational alerts. |

## AirSense

### Environmental intelligence, made operational.

AirSense is our environmental monitoring ecosystem for connected sensors and real-time operational visibility. It brings data streaming, alert processing, and telemetry visualization into one focused system.

<p align="center">
  <img src="./assets/airsense-telemetry.svg" alt="AirSense flow from environmental sensors through real-time streaming and alert processing to operational visualization" width="100%" />
</p>

## How We Engineer

| PURPOSE-BUILT | PERFORMANCE & SCALE | END-TO-END EXECUTION |
| :--- | :--- | :--- |
| Every system begins with the problem it needs to solve—not a template. | Architecture and implementation are shaped for responsiveness, resilience, and sustainable growth. | From product thinking and interface design to engineering, deployment, and ongoing evolution. |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<h2 align="center">Build the system your next stage requires.</h2>

<p align="center">
  Whether it is a digital product, an enterprise platform, or a connected monitoring system, we turn complex requirements into focused, dependable software.
</p>

<p align="center">
  <a href="https://mestechnology.com"><strong>Visit our website</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:info@mestechnology.com"><strong>Start a conversation</strong></a>
</p>

<p align="center">
  <sub>© 2026 MES Technology. Software & Digital Solutions.</sub>
</p>
```

- [ ] **Step 3: Validate local references and content constraints**

Run:

```bash
for asset in enterprise-hero.svg divider.svg airsense-telemetry.svg; do test -f "profile/assets/$asset" || exit 1; done
! rg -n 'shields.io|github-readme-stats|TO[D]O|TB[D]|🚀|✨|🔥' profile/README.md
rg -n '^## Capabilities$|^## AirSense$|^## How We Engineer$|mestechnology.com|info@mestechnology.com' profile/README.md
```

Expected: every local asset exists, the prohibited-content scan is empty, and all required headings and contact links are reported.

- [ ] **Step 4: Review the rendered proportions**

Convert or open the local SVG assets and inspect:

- hero readability at approximately `1200 px` and `600 px` widths;
- telemetry label readability at approximately `1200 px` and `600 px` widths;
- no clipped text, overbright glow, or low-contrast copy;
- README tables remain concise enough to collapse acceptably in GitHub’s narrow layout.

Expected: no clipping or illegible labels at either inspected width.

- [ ] **Step 5: Run final repository checks**

Run:

```bash
git diff --check
xmllint --noout profile/assets/*.svg
git status --short
```

Expected: no whitespace errors, all profile SVGs parse, and only the intended README/assets or plan-tracking changes are listed.

- [ ] **Step 6: Commit the profile redesign**

```bash
git add profile/README.md
git commit -m "feat: redesign organization profile"
```

Expected: the README redesign is committed independently from the visual assets.
