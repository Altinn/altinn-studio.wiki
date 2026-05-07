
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