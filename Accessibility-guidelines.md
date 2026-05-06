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


# Accessibility Standard Operating Procedure — Definition of Good Delivery

> Companion to *Accessibility in Altinn Studio and Altinn apps*. That document covers the **principles** (what accessibility means for us, how our components are built, design and development guidance). This one covers the **process**: how a team plans, builds, tests, ships, and maintains accessible work — and the templates, gates, and severity model we use to do it consistently.
>
> If you find yourself looking up *what* good looks like at a component level, read the companion doc. If you're looking up *how* we run the work, you're in the right place.

## 1. Purpose and scope

- Ensure accessible, compliant, and inclusive deliveries; reduce rework; protect users' rights.
- Applies to all product teams shipping user-facing web or app experiences, including internal tools and public services.
- Standards baseline: Web Content Accessibility Guidelines (WCAG) 2.1 AA today, moving designs and tests toward WCAG 2.2 AA where feasible. For the Norwegian public-sector requirement set (48 criteria) and how we meet it, see the companion doc.

## 2. What "Good Delivery" means

A delivery is accessible enough to ship when:

- no blocker-level Web Content Accessibility Guidelines failures remain
- high and medium issues have owners and target dates
- the testing playbook (automated and manual) has been executed and the evidence is recorded
- the accessibility statement has been assessed and updated if conformance changed
- the team understands the remaining risks and tracks the follow-ups

This is the bar. Anything less is not "Done".

## 3. Roles and responsibilities

### Product Owner
- Owns compliance posture and the accessibility statement lifecycle.
- Ensures accessibility acceptance criteria exist on epics and issues.
- Prioritises accessibility remediation in the backlog by severity and user impact.

### Designers
- Apply the design guidance in the companion doc.
- Document keyboard interaction, focus order, and screen-reader announcements for every non-trivial user interface before it is built.

### Developers
- Apply the development guidance in the companion doc.
- Run automated accessibility checks locally and in continuous integration; fix failures before merge.
- Pair with designers and quality assurance to validate behaviour with assistive technology.

### Quality assurance / Testers
- Execute the testing playbook (section 6), record evidence, and classify severity.
- Verify fixes and guard against regressions during releases.

### Everyone
Accessibility is a shared responsibility. No work is "Done" until accessibility is addressed as defined here.

## 4. Workflow by delivery phase

### 4.1 Discovery and design
- State accessibility goals and constraints in the brief or epic.
- Reuse design system components; document any deviation and why.
- For interactive patterns (dialogs, menus, modals, lists, tables, drag-and-drop): define the keyboard map, focus order, roving `tabindex` if used, Accessible Rich Internet Applications (ARIA) roles and states, live regions, and announced messages.
- Provide content guidance: clear headings, labels, instructions, error prevention, and plain language.
- Specify contrast tokens (≥4.5:1 for body text, ≥3:1 for large text and non-text user interface indicators).
- Prototype with reduced motion enabled and verify zoom and responsive behaviour up to 400%.

### 4.2 Build
- Structure: headings in order, landmarks, lists, tables with proper headers and associations.
- Controls: native elements where possible; expose name, role, and value to assistive technology.
- Focus: logical tab sequence, no traps, visible focus ring, return focus after modal or route changes.
- State: use Accessible Rich Internet Applications attributes to reflect state (`expanded`, `selected`, `invalid`) — not to fix wrong HTML.
- Media: captions for video, transcripts for audio, alt text for images; no auto-play with sound.
- Resilience: handle low bandwidth, offline states, and forced-colors / high-contrast modes gracefully.

### 4.3 Test
- Run automated checks locally and in continuous integration; address violations before code review completes.
- Manual quick pass: keyboard-only, screen-reader smoke test, zoom and reflow, contrast, mobile interaction, forms and validation.
- Cross-browser: at least Chromium and Firefox; include the platform's assistive technology where applicable.
- Record evidence (screenshots, video, screen-reader output) and link issues to the relevant Web Content Accessibility Guidelines criterion.

### 4.4 Release
- Accessibility gate: no open blockers; high and medium issues have owners and timelines.
- Assess accessibility-statement impact; update it if conformance changed or new deviations were introduced.
- Communicate known limitations and mitigations in release notes when user impact is material.

### 4.5 Maintenance
- Allocate recurring time for accessibility hygiene: backlog grooming, retests, dependency updates, regression checks.
- Run periodic manual audits on key flows and newly added components.
- Monitor analytics, error logs, and support tickets for signals of accessibility problems.

## 5. Accessibility Definition of Done (paste into issues and pull requests)

```
- [ ] Design documented: keyboard map, focus order, labels, errors, announcements
- [ ] Contrast, colour, and motion considerations specified and implemented
- [ ] Semantic structure and landmarks implemented; design-system components reused
- [ ] Keyboard-only navigation works; visible focus states present
- [ ] Screen-reader smoke test on primary browsers and platforms; announcements make sense
- [ ] Automated checks (axe, WAVE / ARC, or equivalent) pass — no blocker violations
- [ ] Forms: labels, instructions, required and invalid states, error association and summaries
- [ ] Media: alt text, transcripts, captions provided as applicable
- [ ] Documentation updated; accessibility-statement impact assessed and handled if needed
- [ ] No known blocker-level Web Content Accessibility Guidelines failures remain
```

## 6. Testing playbook

### 6.1 Automated checks
- Local: axe DevTools (or equivalent) in-browser; HTML and Accessible Rich Internet Applications linters.
- Continuous integration: `axe-core`, `pa11y`, `jest-axe`, or equivalent; fail builds on blocker findings.
- Limitation: automated tools catch a fraction of real issues. Manual testing is mandatory.

### 6.2 Manual quick pass
- **Keyboard:** Tab / Shift+Tab, Enter / Space, Arrow keys where applicable. No traps. Logical order. Visible focus. Skip links work.
- **Screen reader:** navigate headings, regions, links, and form controls; verify names, roles, states, and announcements on key flows.
- **Zoom and reflow:** up to 400% without horizontal scrolling for text; responsive layouts remain functional.
- **Contrast:** ≥4.5:1 for body text, ≥3:1 for large text; non-text user interface indicators are perceivable.
- **Forms and errors:** labels connected, helpful messages, programmatic error association, no reliance on colour alone.
- **Motion and media:** respect `prefers-reduced-motion`; provide controls; no auto-play with sound.

### 6.3 Reporting findings
- Reference the Web Content Accessibility Guidelines 2.1 / 2.2 success criterion and a technique example when possible.
- Include steps to reproduce, expected vs actual, environment, evidence, and severity.
- Group duplicates; link related issues and pull requests; add acceptance criteria for the fix and regression checks.

## 7. Severity and triage

| Severity | Definition | When it must be fixed |
|---|---|---|
| **Blocker** | Prevents task completion or critical information access for a group of users. | Before release. |
| **High** | Significant barrier with workarounds. | Next sprint, or within a defined timeframe. |
| **Medium** | Noticeable issue with a reasonable workaround. | Scheduled and tracked. |
| **Low** | Minor issue or enhancement. | Batched; fix when touching relevant code. |

## 8. Accessibility statement workflow

- **When to update:** at major releases, when the conformance level changes, when deviations are introduced or resolved, and at least annually.
- **How:** assess changes during refinement or pull request review. If user-facing accessibility behaviour changed, update the statement on **uustatus.no** and link the issues that document deviations and remediations.
- **Gate:** issues and pull requests cannot be set to Done until accessibility-statement impact has been reviewed and any required updates are made.

## 9. Templates

### 9.1 Accessibility bug template

```
Title: [Component / Flow] fails [Web Content Accessibility Guidelines X.Y.Z Name] at [Page / Route]
Environment: [Browser / Operating system / Device / Screen reader if relevant]
Severity: [Blocker | High | Medium | Low]
Web Content Accessibility Guidelines reference: [e.g., 2.4.3 Focus Order]

Steps to reproduce:
1.
2.
3.

Expected:
-

Actual:
-

Evidence:
- [Screenshots / video / Screen-reader output]

Suggested fix / hints:
-

Owner:
- [Assign team member]
```

### 9.2 Pull request accessibility checklist

```
- [ ] Semantic structure and landmarks are correct
- [ ] All interactive elements have accessible names
- [ ] Keyboard: operable, logical order, visible focus, no traps
- [ ] Screen-reader smoke test performed (note browser / assistive technology)
- [ ] Contrast meets thresholds; not relying on colour alone
- [ ] Forms: labels, required and invalid states, descriptive errors
- [ ] Media alternatives provided (alt, captions, transcripts)
- [ ] Automated checks pass; violations triaged with links
- [ ] Accessibility-statement impact assessed
```

## 10. Tools and resources

- **Automated / Continuous integration:** `axe-core`, `pa11y`, `jest-axe`, WAVE, ARC.
- **Manual aids:** axe DevTools, browser accessibility-tree inspectors, colour contrast analysers.
- **Assistive technology for smoke tests:** NVDA / JAWS (Windows), VoiceOver (macOS / iOS), TalkBack (Android).
- **Design system:** reuse accessible components and follow documented patterns.
- **Learning:** Web Content Accessibility Guidelines Quick Reference, Accessible Rich Internet Applications Authoring Practices, plain-language guides.

## 11. Change log

- *YYYY-MM-DD* — Created initial English Standard Operating Procedure and Definition of Good Delivery.

## 12. Links

- Companion: *Accessibility in Altinn Studio and Altinn apps* (principles, component guidance, Norwegian regulation context)
- Internal: Universal design routine by delivery phase
- Internal: How to test
- Internal: Web Content Accessibility Guidelines test intro (PDF)
- Internal: Accessibility statement guidance
- [Web Content Accessibility Guidelines 2.1 Overview](https://www.w3.org/TR/WCAG21/)
- [Web Content Accessibility Guidelines 2.2 Overview](https://www.w3.org/TR/WCAG22/)
- [Accessible Rich Internet Applications Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [uustatus.no](https://uustatus.no)