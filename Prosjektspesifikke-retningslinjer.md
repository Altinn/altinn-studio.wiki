Her kommer en oversikt over spesifikke retningslinjer for hvert prosjekt.

# Designer
Filene som ligger i [src/Designer](https://github.com/Altinn/altinn-studio/tree/d5a5e7f80163dc5861af2e21edb56034124f96d2/src/Designer) tilhører Studio-verktøyet. Dette er utviklet med frontendkode skrevet i Typescript og backendkode skrevet i C#.

## Frontend
Filene som ligger i [src/Designer/frontend](https://github.com/Altinn/altinn-studio/tree/d5a5e7f80163dc5861af2e21edb56034124f96d2/src/Designer/frontend) tilhører frontenddelen av Studio-verktøyet.

### Teknologier
Designer frontend er en [React](https://react.dev/)-basert app skrevet med [Typescript](https://www.typescriptlang.org/) og som bygges med [Vite](https://vite.dev/). I tillegg er [Tanstack Query](https://tanstack.com/query/latest), [React Router](https://reactrouter.com/), CSS-moduler og [I18Next](https://www.i18next.com/) sentrale verktøy.

### Verktøy for test og kvalitet
Vi bruker [Jest](https://jestjs.io/) til enhetstester for Typescript-koden og kombinerer det med [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) der vi tester React-funksjonalitet.

### Filstruktur
| Mappe | Beskrivelse |
|---|---|
| `admin` |  |
| `app-development` | React-app for appredigeringsverktøyet. |
| `app-preview` | React-app for forhåndsvisning av apper. |
| `dashboard` | React-app for dashbordet. |
| `language` | Tekster. |
| `libs` | Interne biblioteker som vi bruker på tvers av appene. |
| `packages` | Interne biblioteker, men mer omfattende enn bibliotekene i `libs`. Med unntak av `shared`, brukes hvert av disse kun på ett sted. Vi bør ta sikte på å flytte disse slik at de enten ligger nærmere der de brukes eller under `libs`. |
| `resourceadm` | Ressursadmin-appen. Forvaltes av autorisasjonsteamet. |
| `scripts` | Diverse hjelpeskript for utviklere. |
| `studio-root` | React-app for hovedsiden. |
| `testing` | Her ligger ende-til-ende-testene, bruksmønstertestene og diverse testverktøy som brukes på tvers. |

## Backend
Mer info kommer.

## Lokal utvikling
Mer info kommer.

## Ende-til-ende-tester
Vi har satt opp ende-til-ende-tester med [Playwright](https://playwright.dev/). Disse ligger i [src/Designer/frontend/testing/playwright](https://github.com/Altinn/altinn-studio/tree/d5a5e7f80163dc5861af2e21edb56034124f96d2/src/Designer/frontend/testing/playwright).

# App
Filene som ligger i `src/App` er biblioteker som brukes av appene som Studio-verktøyet setter opp.

## `app-frontend-react`
Mer info kommer.

## `app-lib-dotnet`
Mer info kommer.
