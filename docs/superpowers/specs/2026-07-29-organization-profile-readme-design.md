# MES Technology Organization Profile README Design

## Objective

Redesign the MES Technology GitHub organization profile so it feels premium, credible, and technically capable to both enterprise decision-makers and software professionals. The profile will remain entirely in English and will use only currently verified company information.

## Creative Direction

Use an executive editorial style with a dark enterprise-technology aesthetic. Deep navy and near-black surfaces establish authority; restrained cyan and emerald accents connect the presentation to the existing MES identity. Fine grid, telemetry, and signal details may support the composition, but decoration must remain subtle.

The result must avoid emojis, novelty effects, excessive badges, technology-logo walls, exaggerated claims, and visual patterns that feel playful or overly “cyber.”

## Page Structure

### 1. Hero

- A custom, wide-format visual designed for GitHub’s content area.
- MES Technology identity and a concise value proposition.
- A short supporting line positioning the company across web platforms, custom enterprise software, and IoT systems.
- Website and email presented as the only primary actions.

### 2. Company Positioning

A brief editorial introduction that explains the company’s role without unverified scale, client, geography, or performance claims.

### 3. Core Capabilities

Present three balanced capability areas:

1. Web Platforms — responsive applications and sector-specific digital experiences.
2. Custom Software Engineering — full-stack systems, modern frontend architecture, scalable backend services, and cloud deployment.
3. IoT Monitoring — connected sensing, real-time data visibility, telemetry processing, and operational alerts.

The layout should read like clean enterprise panels rather than a long list of services.

### 4. AirSense Spotlight

Use AirSense as the clearest proof of focused technical capability. Explain the environmental monitoring ecosystem through verified functions: sensor monitoring, real-time data streaming, alert processing, and telemetry visualization. A restrained telemetry graphic may accompany the copy.

### 5. Engineering Principles

Condense the existing “Why MES Technology” content into three principles:

- Purpose-built solutions
- Performance and scalability
- End-to-end execution

Language should be confident but specific and should not imply certifications, customer counts, uptime guarantees, or other evidence that is not available.

### 6. Closing Contact

End with a concise invitation to discuss a product, platform, or connected system. Repeat the website and email without adding social channels that are not already verified.

## Visual Assets

- Replace or substantially refine the current generic abstract banner with a MES-specific enterprise hero.
- Retain the existing brand palette but reduce glow intensity and decorative repetition.
- Use custom local SVG assets where they improve hierarchy or explain AirSense.
- Keep motion minimal and optional. The profile must remain polished if GitHub does not play SVG animation.
- Do not rely on third-party statistics cards or dynamic external image services.

## Content and Accessibility

- All meaningful images require descriptive alternative text.
- Decorative dividers use empty alternative text.
- Text embedded in images must not be the only source of essential information.
- Heading levels follow a logical hierarchy.
- Link labels remain understandable without surrounding context.
- The design must remain legible in GitHub light and dark themes.

## Responsive and Platform Constraints

GitHub profile READMEs do not support custom CSS or arbitrary layout code. The implementation will use GitHub-compatible Markdown and conservative HTML. Multi-column presentation must collapse gracefully on narrow screens, with no fixed-width text blocks that force horizontal scrolling.

## Acceptance Criteria

- The organization profile is entirely in English.
- It addresses enterprise buyers and technical readers with equal credibility.
- All claims are supported by the existing company description.
- The opening viewport communicates identity, offering, and contact paths clearly.
- The visual language is premium and restrained, not playful.
- The README renders without broken local assets or external dynamic dependencies.
- The content remains readable on both desktop and mobile-width GitHub views.

## Validation

- Review all relative asset paths from `profile/README.md`.
- Parse new SVG files as XML.
- Scan the README for broken local references and accidental placeholder text.
- Inspect rendered assets at desktop and narrow viewport proportions.
- Review the final diff for unsupported GitHub markup and unverifiable claims.
