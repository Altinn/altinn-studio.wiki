# Accessibility in Altinn Studio and Altinn apps

## What it means for us

We are a team building a low-code GUI used by non-technical people to build digital public services. That gives accessibility a double meaning for us.

**1. Altinn Studio itself must be accessible.** The people who build services in Altinn Studio are not all developers. They include caseworkers, service designers, and subject-matter experts — some of whom rely on keyboard, screen readers, zoom, or other assistive technology. The Studio GUI has to work for them.

**2. The components they pick must produce accessible end-user services.** When a service owner drags a component into a form, the resulting page must be accessible to every citizen who fills it out. The builder should not have to be an accessibility expert to ship an accessible service. Our components have to make that the default outcome.

So our job is not only to build accessible UI for ourselves. It is to build a system where accessibility is the path of least resistance for everyone downstream.

## How our components are built

The components in Altinn Studio and the Altinn app component library are built to meet **all WCAG 2.1 AA requirements** and the WAI-ARIA Authoring Practices, and to go beyond that where it improves real-world use:

- correct semantics by default, with native HTML where possible
- labels, help text, and error messages wired up out of the box
- keyboard behaviour and visible focus baked in, not bolted on
- predictable behaviour across all states (default, hover, focus, disabled, error, loading)
- contrast and reflow tested at the design-token level so themes can't break it
- screen-reader behaviour validated with VoiceOver and NVDA, not only axe
- documentation that flags any prop or pattern that can introduce risk

"Beyond WCAG" means we also care about clarity, predictability, recovery from mistakes, plain language, and cognitive load — things that affect whether real users complete a service, not only whether the page passes a checker.

For Altinn this is not a compliance exercise. It is product quality, inclusion, and trust. The goal is for the platform to work for as many people as possible — both the people building services and the citizens using them.

### Norwegian regulation: requirements for public and private sector

> **The public sector must follow 48 requirements, while the private sector must follow 35 requirements.**
> These are minimum requirements. Filter by public or private sector to show the requirements that apply to your organisation.

Altinn is used by both. We design and build our components to meet the public-sector set (48 requirements) by default, so a service built in Altinn Studio never falls below the strictest minimum — regardless of whether the organisation using the component is public or private.

## Why it matters here specifically

Decisions made in shared components scale. A weak pattern in a shared form field gets repeated across hundreds of services. A good default fixes hundreds of services at once.

That makes accessibility a core quality attribute for the design system, shared components (form fields, validation, error summaries, etc.), form and interaction patterns, and end-to-end service flows.

## What "accessible" actually includes

More than screen reader support. In practice it covers:

- semantic structure (headings, landmarks, native form elements)
- full keyboard access
- visible focus states
- correct names, labels, and instructions
- error messages tied to the right field
- sufficient colour contrast
- support for zoom up to 400% and content reflow
- predictable behaviour (no surprise focus jumps, no auto-submit)
- compatibility with screen readers, voice control, and switch devices
- support for cognitive, visual, hearing, and motor impairments

A component passing axe or Lighthouse is not the same as a component being accessible.

---

## For the design team

You own the patterns and defaults that the rest of Altinn will reuse. Concrete things to do:

### When designing a component

- Define keyboard behaviour explicitly: tab order, Enter, Escape, arrow keys. Don't leave it for dev to invent.
- Specify a visible focus state for every interactive element. Don't rely on the browser default.
- Spec the disabled, hover, focus, error, and loading states. Don't ship a component without them.
- Don't communicate meaning with colour alone. Pair colour with icons, text, or shape.
- Check contrast: 4.5:1 for body text, 3:1 for large text and UI components, on every state.
- Make labels visible. Placeholder-only fields fail.
- Plan for errors: where does the message appear, how is it linked to the field, what does the screen reader hear?

### When designing a form pattern

- Plan the error summary: where it appears, focus management, link behaviour.
- Plan help text placement and how it associates with the field.
- Avoid dynamic content that shifts focus or layout without a clear reason.
- Design for mobile and 400% zoom from the start, not as a follow-up.

### When reviewing a service flow

- Walk through it keyboard-only.
- Check whether the user can recover from a mistake on every step.
- Check whether instructions appear where the user needs them, not buried at the top of the page.

---

## For the dev team

You turn patterns into components that are accessible by default — so the next team that uses them gets accessibility for free.

### When building a component

- Use native HTML first: `<button>`, `<a>`, `<label>`, `<fieldset>`, `<input>`. Reach for ARIA only when no native element fits.
- Connect labels to inputs (`<label for>` or `aria-labelledby`). Connect help text and errors with `aria-describedby`.
- Keep focus visible. Never remove the default outline without replacing it with something equal or better.
- Make sure tab order matches visual order. Avoid `tabindex` values other than `0` and `-1`.
- Manage focus on dynamic UI: dialogs trap focus and restore it on close, error summaries move focus on submit, route changes announce the new page.
- Don't rely on `:hover` or `mousedown` for behaviour. Keyboard users need it too.
- Test with the keyboard, with VoiceOver / NVDA, and at 400% zoom. Not just axe.

### When designing component APIs

- Don't let consumers disable accessibility. For example, don't make `aria-label` optional on icon-only buttons.
- Provide sensible defaults. If a prop can break accessibility, document it.
- For composite components (date pickers, comboboxes, file uploads), follow the WAI-ARIA Authoring Practices rather than inventing your own pattern.

### When writing tests

- Add at least one keyboard-interaction test per interactive component.
- Add automated checks (axe, Storybook a11y addon) but treat them as a floor, not a ceiling.
- Add a screen-reader smoke check for components that change state dynamically.

---

## Build safe defaults into shared components

A shared component should make the accessible path the easy path:

- correct semantics by default
- labels, help text, and errors wired up out of the box
- visible focus baked in
- keyboard behaviour that works without extra work
- predictable behaviour across states
- documentation that flags risky usage

If a component can be used in an inaccessible way, the documentation must explain the risk and how to avoid it.

## Document each component

Every component should explain what it is for, list the known issues, and include short do's and don'ts so the next team picks it up correctly.

A useful component page contains:

- **What it's for** — one sentence on the intended use.
- **Do** — short bullets on the right way to use it.
- **Don't** — short bullets on common misuse and why it breaks accessibility.
- **Known issues** — open accessibility bugs or limitations, with links to the issue tracker.
- **Verify before release** — what consumers must check (keyboard, screen reader, error state, zoom).


Accessibility (WCAG) SOP for Product Teams — Definition of a Good Delivery

This Standard Operating Procedure (SOP) gives product teams (designers and developers) clear, practical guidance to build, test, document, and ship accessible products that comply with WCAG and Norwegian universal design requirements. It defines what “good delivery” means for accessibility and how to achieve it.

This page is the English companion to our Norwegian accessibility routine. It consolidates roles, workflows, checklists, and templates so teams can execute consistently.

1. Purpose and Scope

Purpose: ensure accessible, compliant, and inclusive experiences, reduce churn and rework, and protect users’ rights.

Applies to: all product teams delivering user-facing web or app experiences, including internal tools and public services.

Standards baseline: WCAG 2.1 AA (recommend upgrading designs and tests toward WCAG 2.2 AA where feasible).

2. Key Definitions

Universal Design (Accessibility): designing products usable by the widest range of people, regardless of ability, situation, or device.

WCAG: international success criteria organized under four principles: Perceivable, Operable, Understandable, Robust (POUR).

Assistive Technologies (AT): screen readers, screen magnifiers, voice control, switch devices, text-to-speech, braille displays.

Accessibility Statement: the public record of conformance and known deviations, kept up to date on uustatus.no (for applicable services).

Good Delivery (Accessibility): no blocker-level WCAG failures; high/medium issues triaged with owners and dates; tests executed and documented; statement assessed and updated when needed; team understands the remaining risks and follow-ups are tracked.

3. Roles and Responsibilities

3.1 Product Owner

Owns compliance posture and the accessibility statement lifecycle.

Ensures accessibility acceptance criteria exist for issues and epics.

Prioritizes accessibility remediation in the backlog based on severity and user impact.

3.2 Designers

Design with accessibility from the start, using accessible components and patterns.

Document keyboard interaction, focus order, and screen reader announcements for every complex UI.

Specify color and contrast, error messaging, labels, and instructions; avoid color-only cues.

Provide alternatives for media, animations, and complex graphics.

3.3 Developers

Implement semantic HTML, appropriate ARIA only when necessary, and maintain correct focus management.

Ensure full keyboard operability, visible focus, and accessible names for controls.

Include automated accessibility checks locally and in CI; fix failures before merge.

Pair with designers/QA to validate behavior with assistive tech and browsers/devices.

3.4 QA / Testers

Run the testing playbook (automated + manual), record evidence, and classify severity.

Verify fixes and guard against regressions during releases.

3.5 Everyone

Accessibility is a shared responsibility. No work is “Done” until accessibility is addressed as per this SOP.

4. Workflow by Delivery Phase

4.1 Discovery and Design

State accessibility goals and constraints in briefs and epics.

Use accessible components from the design system; document any deviations.

For interactive patterns (dialogs, menus, modals, lists, tables, drag-and-drop): define keyboard map, focus order, roving tabindex (if used), ARIA roles/states, live regions, and announced messages.

Provide content guidance: clear headings, labels, instructions, error prevention, and plain language.

Contrast: specify tokens meeting at least 4.5:1 for text (3:1 for large text) and sufficient non-text contrast for UI indicators.

Prototype with reduced motion and check zoom/responsive behavior up to 400%.

4.2 Build

Structure: headings in order, landmarks/regions, lists, tables with proper headers and associations.

Controls: use native elements where possible; ensure labels, name/role/value are exposed to AT.

Focus: logical tab sequence, no focus traps, visible focus ring, return focus after modal/route changes.

State: use ARIA carefully to reflect state (expanded, selected, invalid), not to fix incorrect HTML.

Media: captions for video, transcripts for audio, alt text for images; avoid auto-play with sound.

Performance and resilience: handle low bandwidth, offline states, and high-contrast modes gracefully.

4.3 Test

Run automated checks locally and in CI; address violations before code review completes.

Manual checks: keyboard-only pass, screen reader smoke test, zoom/resize, color/contrast, mobile interaction, forms and validation.

Cross-browser: test at least Chromium and Firefox; include platform assistive tech where applicable.

Record evidence (screenshots/video, SR output snippets) and link to issues with WCAG references.

4.4 Release

Accessibility gate: no blocker-level issues open; high/medium issues have owners and timelines.

Assess impact on the accessibility statement; update if conformance changed or new deviations were introduced.

Communicate known limitations and mitigations in release notes when user impact is material.

4.5 Maintenance

Allocate recurring time for accessibility hygiene: backlog grooming, retests, dependency updates, regression checks.

Run periodic manual audits on key flows and newly added components.

Monitor analytics, error logs, and support tickets for signals of accessibility problems.

5. Accessibility Definition of Done (copy for issues/PRs)

Design documented: keyboard map, focus order, labels, errors, announcements.

Contrast, color, and motion considerations specified and implemented.

Semantic structure and landmarks implemented; components from the design system reused where possible.

Keyboard-only navigation works; visible focus states present for interactive elements.

Screen reader smoke test on primary browsers/platforms; announcements make sense.

Automated checks (axe, WAVE/ARC or equivalent) pass with no blocker violations.

Forms: labels, instructions, required/invalid states, error association and summaries.

Media: alt text/transcripts/captions provided as applicable.

Documentation updated; impact on accessibility statement assessed and handled if needed.

No known blocker-level WCAG failures remain.

6. Testing Playbook

6.1 Automated Checks

Local: run axe DevTools or equivalent in-browser; linters for HTML/ARIA.

CI: integrate axe-core, pa11y, or equivalent; fail builds on blocker findings.

Limitations: automated tools catch a subset of issues; manual testing remains mandatory.

6.2 Manual Tests (Quick Pass)

Keyboard: Tab/Shift+Tab, Enter/Space, Arrow keys where applicable; no traps; logical order; visible focus; skip links work.

Screen reader: navigate headings, regions, links, form controls; verify names, roles, states and announcements on key flows.

Zoom and reflow: up to 400% without horizontal scrolling for text content; responsive layouts remain functional.

Color/contrast: verify 4.5:1 for text, 3:1 for large text; non-text UI indicators are perceivable.

Forms and errors: labels connected, helpful messages, programmatic association of errors, no reliance on color alone.

Motion/media: respect reduced motion; provide controls; avoid auto-play with sound.

6.3 Reporting Findings

Reference WCAG 2.1 success criteria and technique examples when possible.

Include steps to reproduce, expected vs actual, environment, screenshots/video, and severity.

Group duplicates; link related issues and PRs; add acceptance criteria for fixes and regression checks.

7. Severity and Triage

Blocker: prevents task completion or critical information access for a group of users. Must fix before release.

High: significant barrier with workarounds. Prioritize in the next sprint or within a defined timeframe.

Medium: noticeable issue with reasonable workaround. Schedule remediation and track.

Low: minor issue or enhancement. Batch and fix when touching relevant code.

8. Accessibility Statement Workflow

When to update: at major releases, when conformance level changes, when new deviations are introduced or resolved, and at least annually.

How: assess changes during refinement or PR review; if user-facing accessibility behavior changed, update the statement on uustatus.no and link issues documenting deviations and remediations.

Gate: issues/PRs cannot be set to Done until the statement impact is reviewed and required updates are made.

9. Templates

9.1 Accessibility Bug (Issue) Template

Title: [Component/Flow] fails [WCAG X.Y.Z Name] at [Page/Route]
Environment: [Browser/OS/Device/Screen reader if relevant]
Severity: [Blocker | High | Medium | Low]
WCAG reference: [e.g., 2.4.3 Focus Order]

Steps to reproduce:
1. 
2. 
3. 

Expected:
- 

Actual:
- 

Evidence:
- [Screenshots / video / SR output snippet]

Suggested fix / hints:
- 

Owner:
- [Assign team member]


9.2 PR Accessibility Checklist

- [ ] Semantic structure and landmarks are correct
- [ ] All interactive elements have accessible names
- [ ] Keyboard: operable, logical order, visible focus, no traps
- [ ] Screen reader smoke test performed (note browser/AT)
- [ ] Color/contrast meets thresholds; not relying on color alone
- [ ] Forms: labels, required/invalid states, descriptive errors
- [ ] Media alternatives provided (alt, captions, transcripts)
- [ ] Automated checks pass; violations triaged with links
- [ ] Impact on accessibility statement assessed


10. Tools and Resources

Automated/CI: axe-core, pa11y, jest-axe, WAVE/ARC.

Manual aids: axe DevTools, browser accessibility tree inspectors, color contrast analyzers.

Assistive tech for smoke tests: NVDA/JAWS (Windows), VoiceOver (macOS/iOS), TalkBack (Android).

Design system: use accessible components and follow documented patterns.

Learning: WCAG Quick Reference, inclusive language guides, ARIA Authoring Practices.

11. Change Log

6 May 2026: Created initial English SOP and Definition of Good Delivery.

12. Links

What universal design means for our organization (internal)

UU routine by delivery phase (internal)

How to test (internal)

WCAG test intro (internal PDF)

Accessibility statement guidance (internal)

WCAG 2.1 Overview: https://www.w3.org/TR/WCAG21/

WCAG 2.2 Overview: https://www.w3.org/TR/WCAG22/

ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/