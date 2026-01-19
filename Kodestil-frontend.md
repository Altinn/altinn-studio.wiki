Her er en oversikt over regler som vi følger i frontendkoden.

> [!NOTE]
> Denne siden er under arbeid.

# Typescript
## Koderegler
- Funksjoner skal alltid ha returtype.
- I utgangspunktet skal ikke en modul eksportere andre funksjoner enn dem som brukes utenfor modulen. Unntaket er når det er noe vi ønsker å ha en direkte enhetstest på.
- Funksjoner som brukes internt i en annen funksjon skal ligge i samme mappe som funksjonen de brukes i.
- Objekttyper som det utføres mange handlinger på bør defineres som klasser. Tilhørende funksjoner bør samles i denne klassen i stedet for å være definert i en separat `utils`-fil.
- Ternære uttrykk skal ikke nøstes. I stedet bør vi bruke `else if` (eventuelt `switch` hvis det går) eller dele opp uttrykket i flere funksjoner. Alle former for nøstede uttrykk bryter med prinsippet om å ikke ha mer enn ett abstraksjonsnivå.

## Navnekonvensjoner
- Filer og mapper som eksporterer én ting skal ha samme navn som det de eksporterer. For eksempel skal en fil som kun eksporterer typen `ExampleType` hete `ExampleType.ts`. Unntaket er når det er tilrettelagt for å eksportere flere ting i samme kategori. For eksempel kan en fil hete `constants.ts` selv om den bare eksporterer én konstant.
- Filer og mapper som eksporterer mer enn én ting skal navngis med “Kebab case”. Det vil si at ordene er adskilt med bindestrek. Et eksempel er `dom-utils` for en mappe som eksporterer flere funksjoner relatert til DOM-modellen.
- Suffikset `utils` skal brukes på filer og klasser som samler funksjoner for en gitt datatype eller komponent.
- Typer som brukes på nettverksforespørsler skal ha et av suffiksene `Payload`, `Response` eller `Params` avhengig av hvilken rolle typen har.
- Lister skal navngis enten i flertallsform av enheten som listes opp (for eksempel `options`) eller med et suffiks som `List` eller `Group` (for eksempel `optionList`).

## Enhetstester
Vi bruker [Jest](https://jestjs.io/) som testverktøy for Typescript.

### Bruk av `describe`-blokker
Enhetstester for en gitt funksjon skal grupperes i en `describe`-blokk med navnet på funskjonen. Vi grupperer også alle tester i samme fil i én stor `describe`-blokk, siden enkelte kodeverktøy (f.eks. Webstorm) har hjelpemidler som da gjør det enkelt å utløse alle testene i filen.

Eksempel:
```typescript
describe('filnavn', () => {
  describe('function1', () => {
    it('Returns true when given a string', () => {
      const result = function1('test');
      expect(result).toBe(true);
    });

    it('Returns false when given a number', () => {
      const result = function1(12);
      expect(result).toBe(false);
    });
  });

  describe('function2', () => {
    it('Returns the given string backwards', () => {
      const result = function2('abc');
      expect(result).toBe('cba');
    });
  });
});
```

### `it` eller `test`?
Funksjonene `it` og `test` er ekvivalente. Bruk `it` når det kombinert med den første parameteren kan leses som en setning, som i eksemplene over. I alle andre tilfeller, bruk `test`.

## Enum kontra kombinasjonstype
Noen ganger må vi velge om vi skal bruke et `enum` eller en type som ganske enkelt sier hvilke verdier en variabel skal ha.

Eksempel på enum:
```typescript
enum Size {
  Small = 'small',
  Medium = 'medium',
  Large = 'large',
}
```

De samme verdiene som en kombinasjonstype:
```typescript
type Size = 'small' | 'medium' | 'large';
```

Fordelen med et enum er at det er lett å finne frem til stedene hvor det er brukt og at det er mulig å iterere over de ulike verdiene. Det krever imidlertid mer kode å definere det, og det må alltid importeres når det tas i bruk. Vi følger derfor følgende regel:

_Vi bruker enum i tilfeller hvor vi på minst ett sted i koden må iterere over de gyldige verdiene. I alle andre tilfeller bruker vi kombinasjonstyper._

# React
## Generelt
- React-komponenter skal kun inneholde kode relatert til presentasjon av data. Databehandlingen skal være definert i egne filer som ikke er avhengige av React-rammeverket. Det vil si at en React-komponent ikke skal ha noe forhold til strukturen til dataen den behandler. Alt av dataekstrahering og ‑modifikasjon skal skje ved hjelp av funksjoner som er definert utenfor komponentkoden.
- Vi bruker CSS-moduler knyttet til hver komponent. Filnavnet skal være det samme som komponentnavnet med suffikset `.module.css`. Vi ønsker å adskille stilrelatert kode fra det faktiske innholdet, så unngå å bruke `style`-egenskapen så langt det lar seg gjøre.
- Så langt det er mulig bruker vi Reacts innebygde on-egenskaper fremfor Javascripts addEventListener.
- `React.Children` skal ikke brukes. Se [Reacts dokumentasjon om alternativer](https://react.dev/reference/react/Children#alternatives).
- `React.cloneElement` skal ikke brukes. Se [Reacts dokumentasjon om alternativer](https://react.dev/reference/react/cloneElement#alternatives).

## Navnekonvensjoner
- Egenskaper med funksjoner som blir utløst av hendelser skal prefikses med `on`, for eksempel `onChange`. Hvis egenskapen kaller en funskjon som er definert innenfor samme komponent, bør denne hete `handle` pluss navnet på den samme hendelsen, for eksempel `onChange={handleChange}`.
- Funksjonsnavn skal bare starte med `handle` når navnet beskriver hva funksjonen blir utløst av, ikke hva funksjonen gjør. For eksempel skal ikke en funksjon hete `handleSave` hvis funksjonen utfører selve lagringen; da bør den bare hete `save`. Men det går fint å skrive `onChange={save}`.
-En komponents egenskaper skal ikke overstyre egenskaper med samme navn på underkomponenter. For eksempel hvis en komponent inneholder en knapp, og denne komponenten har en egenskap med navnet `onClick`, må knappens `onClick`-funksjon kalle forelderkomponentens `onClick`-funksjon med samme data. Dersom det er ønskelig å bruke knappens `onClick`-funksjon til å utløse en funksjon på forelderkomponenten med andre parametre eller i mer spesifikke tilfeller, må funksjonen på forelderkomponenten ha et annet navn.
- Hooks som er bygget på `useQuery` har suffikset `Query`.
- Hooks som er bygget på `useMutation` har suffikset `Mutation`.

## Komponenttester
Vi bruker [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) til testing av komponenter.

- Selektorer i testene skal velges i henhold til [retningslinjene for prioritet](https://testing-library.com/docs/queries/about/#priority).
- Alle funksjoner som brukes av React-komponenter (altså funksjonene på toppen av databehandlingslaget) skal ha egne enhetstester.
- Vi bruker `toBeInTheDocument` i testene for å verifisere at et element er tilgjengelig. (En `get`-funksjon er i utgangspunktet tilstrekkelig; `toBeInTheDocument` er kun for å tydeliggjøre hva vi tester.)

## Bruk av `Context`
`Context` er et veldig nyttig verktøy i React, men det er viktig å bruke det med omhu. Selv om det kan spare oss for mange linjer kode, gjør det det også vanskeligere å se hvilke data en komponent er avhengig av og hvor den kommer fra. Vi bruker `Context` til å løse følgende problemstillinger:

- **Innhenting av data fra en globalt tilgjengelig kilde.** Det kan være data fra Tanstack Query-lageret eller data fra brukerens nettleser, som for eksempel informasjonskapsler. Fordelen med å bruke `Context` i denne sammenhengen er at det gjør det lett å mocke denne dataen i testene. React Router faller også inn under denne kategorien, men der er `Context` bygget inn i verktøyene. I tester som er avhengige av React Router bør vi bruke `MemoryRouter` til å mocke parametrene fra adressen.
- **Sending av data mellom sammensatte komponenter.** Noen komponenter, særlig i `@studio/components`, er laget for å bli brukt sammen med hverandre. Når en slik komponent er avhengig av data fra en forelderkomponent, er `Context` den mest naturlige løsningen.
- **Internt i store komponenter.** I noen situasjoner kan det gi mening å bruke `Context` til å håndtere tilstandsdata i en stor komponent for å unngå såkalt "props-drilling". Dette går imidlertid negativt ut over skalerbarheten til underkomponentene som bruker denne dataen, så det er viktig å kun gjøre dette når underkomponentene ikke skal gjenbrukes i andre deler av løsningen. I disse situasjonene bør vi alltid vurdere å sende dataen gjennom propper i stedet.

I alle situasjoner som ikke er omtalt over, sender vi data gjennom propper. Det kan ofte være fristende å bruke `Context` for å redusere antallet propper, men det løser egentlig ikke så mye, siden komponenten fortsatt har like mange **avhengigheter** til informasjon. `Context` gjør det bare vanskeligere å finne kilden til informasjonen. Hvis en komponent har veldig mange propper, kan det være et symptom på at dataen er dårlig strukturert.

# CSS og HTML
## Generelt
- Globale CSS-variabler innenfor en pakke skal være prefikset med pakkenavn.
- Visuell fremstilling skal som hovedregel implementeres med CSS. For eksempel bruker vi `border` i CSS i stedet for `<hr>` (`divider`) i HTML. På den måten opprettholder vi et tydelig skille mellom stil og innhold.
- Unngå å bruke `position` i CSS så langt det er mulig. Mye posisjonsproblematikk kan løses ved hjelp av `flex` og `grid`.
- Unngå å hardkode verdier som farger og størrelser. Bruk CSS-variabler, og helst noen som er i bruk flere steder. Et unntak her er mediaspørringer, hvor variabler ikke er tilgjengelige.
- Bruk relative enheter (som `rem` og `em`) til å angi størrelser på skrift, ikoner og avstander. Da sikrer vi at størrelsene følger brukerens innstillinger.
- Bruk pseudoklasser fremfor egendefinerte klasser og attributtselektorer der det lar seg gjøre. Bruk for eksempel `:hover` i stedet for å bruke Javascript til å utlede hvorvidt musen er over elementet eller ikke, og `:disabled` i stedet for `[disabled]`.
- `!important` skal kun brukes som en siste utvei, dersom det ikke er mulig å øke spesifisiteten innen rimelighetens grenser.

## Klassenavn
- Vi skiller på to typer klassenavn: _Hovedklasser_, som beskriver hva noe er, og _tilstandsklasser_, som beskriver en tilstand.
  - En hovedklasse bør være et substantiv, for eksempel `button`.
  - En tilstandsklasse bør fortelle hva tilstanden er, for eksempel `closed` eller `withValue`.
- Alle elementer som har én eller flere tilstandsklasser bør også ha en hovedklasse. Når vi bruker en tilstandsklasse i en CSS-selektor, bør vi også referere til hovedklassen, for eksempel `.textField.empty` (her er `textField` hovedklassen og `empty` tilstandsklassen). Hadde vi brukt [BEM-konvensjonen](https://css-tricks.com/bem-101/), ville dette tilsvart `.textField--empty`.
- Vi bruker ikke BEM-konvensjonen. Når vi bruker CSS-moduler kombinert med regelen over, løser vi de samme utfordringene som BEM-konvensjonen ville løst.
- Klassenavn skal i utgangspunktet ikke forholde seg til utseendemessige forhold. For eksempel bør vi unngå klassenavn som `red` og `withSpacingOnTop`. Se det første punktet for eksempler på gode klassenavn.