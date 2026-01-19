Her er en oversikt over retningslinjene vi følger når vi deler kodeeendringer ("pull requests"/PR-er).

# Praktiske retningslinjer

## Skriv en tydelig beskrivelse

Skriv en tydelig beskrivelse av endringen, slik at jobben blir enklere for den som skal revidere koden. Referer til relevante saker og legg ved bilder/videoer hvis endringene er visuelle. Redegjør for valgene du har tatt.

Bruk beskrivelsesmalen for det den er verdt. Hvis det er noe i malen som ikke er relevant, fjern det, så ikke beskrivelsen ser uferdig ut. Ikke la det stå igjen ting som “#{issue number}” og umerkede sjekkbokser. Ellers vil den som skal revidere koden bli usikker på om du har tatt stilling til alt.

Referer til saker på Github-tavla hvis du kan. Kodeendringen kan være relevant for en sak selv om den ikke løser saken direkte. Hvis du for eksempel legger til en komponent fordi du trenger den for å løse en større sak, så er komponenten relevant for den saken. Hvis det likevel ikke er noen sak å referere til, gi en forklaring på hvorfor endringen er viktig. Det bør du helst også ha avklart med teamet på forhånd.

En god beskrivelse er ikke bare viktig for dem som skal kvalitetssikre koden. Den gjør det lettere for **hele teamet** å se hvilke endringer som er gjort bakover i tid. Det er spesielt nyttig når vi studerer historikken for å finne bakgrunnen for en gitt kodelinje, så husk at beskrivelsen forblir lagret etter at koden er inne og at den kan bli brukt som en referanse i fremtiden. I motsetning til kommentarer i koden, kan ikke en PR-beskrivelse bli utdatert, siden den hører til et bestemt punkt i historikken.

## Hold endringene små
Hvis endringen er stor, undersøk om du kan dele den opp på en hensiktsmessig måte. De som skal revidere og teste koden vil ikke kunne gjøre det på en god måte når endringen er stor. Med små endringer gjør du ikke bare jobben enklere for oss andre; du vil også få den ut raskere og du unngår omfattende kodekonflikter. Risikoen for feil blir også redusert siden de som tester og reviderer koden ikke går glipp av viktige detaljer.

Selv om endringen er liten, skal en kodeendring bare løse én ting. Hvis du vil benytte anledningen til å fikse noen andre småting i samme slengen, opprett egne grener for dette. Slike “småting” kan fort utløse diskusjoner som gjør at det tar tid å få ut koden selv om hovedproblemet er løst. Endringstransaksjoner som løser flere ting på én gang gjør det også vanskeligere å bruke versjonshistorikken som et feilsøkingsverktøy.

## Vær tålmodig
Gi teamet tid til å plukke opp saken og gå gjennom koden. Bidra gjerne til test, revisjon og dokumentasjon på andre områder mens du venter. Dette arbeidet er minst like viktig som arbeidet med å skrive selve koden. Husk også at de andres endringer er like viktige som din egen. Dette er teamarbeid.

Hvis du er avhengig av en bestemt endring for å komme deg videre, er det også lurt å passe på at du ikke låser deg til den ene oppgaven.

Hvis endringen er liten og konsis, skal ikke flettekonflikter være et stort problem. Hvis de oppstår, bør det da gå raskt å løse dem.

## Kvalitetssikre koden selv på forhånd
Gjør det du kan selv for å kvalitetssikre koden på forhånd. Dette innebærer å korrekturlese egen kode og sørge for tilfredsstillende testdekning. Pass på at du følger prinsippene som er beskrevet på de øvrige sidene i denne wikien. Hvis du er usikker på en måte du har løst noe på, eller hvis du har vanskeligheter med å få alle sjekker til å gå grønt, forhør deg med en annen utvikler, slik at du får løst opp i problemene før koden går over i revisjonsfasen.

Legg ut koden slik du selv ønsker å finne den.

## Sørg for at sjekkene går grønt
Pass på at alle sjekker går grønt før du markerer at koden er klar. Sett endringsforespørselen i kladdemodus for å utløse sjekkene i Github. Selv om de har kjørt grønt lokalt, kan resultatet av ulike årsaker bli annerledes på Github, selv om det normalt ikke skal skje. Unntaksvis er det greit at testdekningssjekkene ikke blir bestått, men da skal det være gode grunner til det, som for eksempel begrensninger i testverktøyene våre. Pass i så fall på å forklare dette i beskrivelsen eller som en kommentar.

## Vær åpen for diskusjon
Vær åpen for andre synspunkter. Hvis du er uenig med kommentarene til den som har revidert koden, må du også argumentere for dine valg. Det er slik vi får gode diskusjoner og gode resultater. Argumentene dine veier tungt når du refererer til grunnleggende prinsipper i programvareutvikling og retningslinjene som er beskrevet i denne wikien.

Vær også åpen for at den som reviderer koden ikke oppdager alt i første omgang. Den beste koden er den som blir formet og finjustert over mange omganger.

Husk at den som reviderer koden din ikke gjør det for å gi deg kritikk, men for å hjelpe. Dette er samarbeid.

## Annonser viktige endringer
Hvis du introduserer noe helt nytt, enten det er ny funksjonalitet eller en ny måte å løse et problem på, inviter gjerne til et møte for felles kodegjennomgang med flere teammedlemmer.

# Retningslinjer for bruk av Git- og Github-funksjonalitet

## Generelt

- Hvis ikke endringen du jobber med er kritisk, plasser den nederst i “review”-svømmebanen når den er klar.
- Unngå å bruke “force push” etter å ha markert at koden er klar for gjennomgang. Det endrer versjonshistorikken og kan gjøre det vanskelig for den som reviderer koden å se hvilke endringer som har kommet til i etterkant. Det kan også føre til problemer hvis vedkommende har lastet ned grenen lokalt.
- Ikke trykk på “resolve” på diskusjoner som andre har startet (men unntak av diskusjoner som er startet av et automatisert verktøy som ikke lukker dem selv). Hvis du bruker “commit suggestion”, blir diskusjonen løst av seg selv, og det er greit.
- Bruk “re-request review” når du mener at du har løst eller svart ut at alt du har fått kommentarer på.

## Etiketter
_Her kommer retningslinjer for bruk av etiketter. Avventer oppdaterte etiketter etter endring til monorepostruktur._

## Coderabbit
Vi bruker KI-verktøyet Coderabbit til å gi tilbakemeldinger på PR-er. Her er noen tips for hvordan du kan bruke verktøyet på en måte som er til nytte både for deg selv og for dem som ser på PR-en:
- Svar på tilbakemeldingene, slik at andre som ser over PR-en kan se at du har tatt stilling til dem, eller, enda viktigere, hvorfor du har ignorert en tilbakemelding som du mener ikke er relevant.
- Som standard kommenterer ikke Coderabbit på PR-er i kladdemodus. Det er imidlertid veldig nyttig å kjøre en gjennomgang med Coderabbit før du åpner PR-en, slik at du får et ekstra ledd med kvaklitetskontroll før du eksponerer endringene til teamet. Det kan du gjøre ved å skrive `@coderabbitai review` i en kommentar på PR-en.
- Coderabbit er villig til å lære. Hvis den skriver noe som er i strid med våre retningslinjer, kan du informere den om det i en kommentar, så vil den ta med seg det til senere.
- Hvis Coderabbit påpeker noe som egner seg til å løse som en separat sak, kan du be den om å opprette en sak.

# Retningslinjer for PR-titler
Vi bruker standarden [Conventional Commitst](https://www.conventionalcommits.org/en/v1.0.0/) i titlene på PR-ene. Det gjør at vi kan bruke tittelen som inndata til automatiserte jobber som generering av endringslogger. Til typer bruker vi [Angulars konvensjon](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines), som er beskrevet i tabellen under. I utgangspunktet bør en PR være begrenset til å kun omfatte endringer av én type, men dersom den passer til flere, bruk den som står høyest oppe i tabellen. Hvis en endring for eksempel passer med både `fix` og `refactor`, er det `fix` som skal brukes.

| Type | Forklaring | Eksempel |
|---|---|---|
| `feat` | Ny funksjonalitet. | `feat: Add delete button to the text resource overview` |
| `fix` | Øvrige funksjonelle endringer. | `fix: Align buttons in the settings dialog` |
| `perf` | Endringer som forbedrer ytelsen til løsningen som er eksponert mot brukerne, men som ikke er funksjonelle. | `perf: Remove redundant useEffect dependencies from the code list editor` |
| `test` | Endringer som kun gjelder automatiserte tester. | `test: Add tests for 404 errors on the layout endpoint` |
| `build` | Endringer i byggesystemet og eksterne avhengigheter. | `build: Update The Design System to version 1.0.1` |
| `ci` | Endringer forbundet med kontinuerlig integrasjon, som Github Workflows. | `ci: Add a lint rule for maximum number of parameters in a function` |
| `docs` | Endringer i dokumentasjon, for eksempel Storybook eller Swagger. | `docs: Fix typo in the Swagger docs for the app status endpoint` |
| `refactor` | Endringer i kodestruktur, som opprydning, endring av variabelnavn osv. Ikke bruk denne på endringer som er synlige for brukerne eller endringer i API-er. Som en tommelfingerregel, kan `refactor` brukes dersom det ikke er nødvendig å endre på testene. | `refactor: Split up the addLayoutSet function` |
| `style` | Endringer i kodestil. Dette er i stor grad automatisert i vår kode, så denne skal det sjeldent være nødvendig å bruke. (Og for å oppklare en vanlig misforståelse: Begrepet "style" har ingenting med CSS å gjøre i denne sammenhengen. For CSS gjelder de samme reglene som for all annen kode.) | `style: Replace tabs with spaces` | 

I tillegg til disse, er `chore` en etablert type, som blant annet brukes i de automatiserte PR-ene til Renovate. Bruk denne som en siste utvei hvis ingenting annet passer.

I tillegg til å følge denne syntaksen, er det viktig at tittelen omfatter hva som blir endret og hvor endringen skjer. Det siste kan sløyfes hvis det er implisitt.