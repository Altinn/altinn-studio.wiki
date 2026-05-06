# Define accessibility

Accessibility means designing and building Altinn Studio GUI and Altinn app components so that people can perceive, understand, navigate and use them in a robust way, regardless of functional ability, context or assistive technology.

For Altinn, accessibility is not only about compliance. It is also about product quality, inclusion and trust. The goal is to make the platform and its components work for as many people as possible, across different services, devices and situations.

## Understand why this matters

Accessibility decisions made in shared components affect many services at once.

When a design pattern, component or interaction works poorly, the problem can be repeated across multiple forms, apps and user journeys. When accessibility is built in well, teams can reuse safe patterns and reduce risk across the platform.

This makes accessibility a core quality attribute for:
- design systems
- shared components
- form patterns
- interaction patterns
- validation patterns
- content presentation
- end-to-end service flows

## Understand what accessibility includes

Accessibility includes more than screen reader support.

In Altinn Studio GUI and Altinn app components, accessibility includes:
- clear structure and semantics
- keyboard access
- visible focus
- correct names, labels and instructions
- understandable error handling
- sufficient colour contrast
- support for zoom and reflow
- predictable behaviour
- compatibility with assistive technologies
- support for users with cognitive, visual, hearing and motor impairments

A component is not accessible only because it looks simple or passes a single automated test.

## Treat accessibility as a product requirement

Accessibility must be treated as a product requirement from the start.

For internal Altinn teams, this means accessibility should influence:
- component design
- API design where it affects UI behaviour
- default states and variants
- content requirements
- design tokens
- interaction models
- quality assurance
- documentation
- release decisions

Accessibility should not be added late as a separate review activity only.

## Build safe defaults into components

Shared components should make the accessible choice the easiest choice.

This means components should, when possible:
- use correct semantics by default
- expose labels and help text in clear ways
- connect errors to the right fields
- support keyboard interaction without extra work
- provide visible focus states
- avoid depending on colour alone
- behave predictably across states
- guide teams toward accessible usage

If a component can be used in an inaccessible way, the documentation should explain the risk clearly.

## Reduce accessibility risk at platform level

Platform teams have a special responsibility because their choices scale.

A weakness in a shared component or pattern can create repeated barriers across many services. A strong accessible default can improve quality across the same services.

For Altinn teams, this means the responsibility is not limited to whether a single component can technically meet requirements. The responsibility also includes:
- whether the component encourages correct use
- whether the design supports understanding
- whether the documentation explains limitations
- whether teams can test the component in realistic user flows
- whether customisation options introduce hidden risk

## Design for real use, not ideal use

Components should work in real situations, not only in ideal demos.

Users may:
- use keyboard only
- use screen readers
- zoom the interface
- use mobile devices
- need extra time
- rely on clear language and clear feedback
- make mistakes and need help recovering

Accessibility work should reflect these situations in design, implementation and testing.

## Define responsibility clearly

Accessibility in Altinn is a shared responsibility.

For teams that build Altinn Studio GUI and Altinn app components, this includes responsibility for:
- accessible interaction design
- accessible visual design
- semantic HTML and ARIA only when needed
- robust keyboard behaviour
- screen reader behaviour
- responsive behaviour
- clear documentation
- realistic test coverage
- known limitations and follow-up

Service owners are still responsible for the final service, but internal platform teams are responsible for making safe and accessible implementation easier.

## Document intended use and risky use

Each shared component should explain:
- what the component is for
- when it is a safe choice
- when another pattern is better
- what accessibility requirements apply
- what teams must verify before release
- what customisation may increase risk

This is especially important for components used in forms, where labels, help text, validation, dynamic updates and error messages affect whether users can complete a task.

## Test beyond automated checks

Automated testing is useful, but it is not enough.

Teams should also test:
- keyboard-only use
- screen reader behaviour
- focus order
- zoom and reflow
- error handling
- dynamic updates
- mobile behaviour
- realistic form completion

This matters especially for components with:
- custom interaction patterns
- composite behaviour
- conditional visibility
- asynchronous updates
- file upload
- date input
- selection controls
- validation and error summary patterns

## Use accessibility to improve the system

Accessibility findings should improve the shared system, not stay local.

If one team discovers that a component pattern fails users, the result should be used to improve:
- the component itself
- design guidance
- implementation guidance
- examples
- testing guidance
- safe defaults

This helps prevent the same issue from appearing across multiple apps.

## Remember the main point

Accessibility means building Altinn Studio GUI and Altinn app components so that more people can use services successfully, independently and with confidence.

For Altinn’s internal teams, accessibility is a shared product responsibility. It must be built into design, components, defaults, documentation and testing from the start.