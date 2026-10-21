
[PROG2052 Integrasjonsprosjekt  Prosjektstatusrapport Gruppe 14.pdf](https://github.com/user-attachments/files/33579821/PROG2052.Integrasjonsprosjekt.Prosjektstatusrapport.Gruppe.14.pdf)


  |  [[text](url)](https://studntnu-my.sharepoint.com/:w:/g/personal/artjo_ntnu_no/IQAdz3D4QGkmQ5pjG_0SWarwAUWYxaQ3O-blzsFzB5kijM0?e=aeyfcw)
-- | --
Prosjekt | Study Buddy
Gruppe | Ifeoluwa Ayanfeoluwa Oyetoyan, Beab Tesfaye, Art Jørstad Olson
Dato | 16.10.2026
Versjon | 1.0
Repository og demonstrasjon | https://github.com/beabt05/Integrasjonsprosjekt-Gr.14

Denne malen samler status, krav, arkitektur, detaljdesign og MVP.
 
## Innhold
 
1. [Kort statusrapport](#1-kort-statusrapport)
2. [Kravspesifikasjoner](#2-kravspesifikasjoner)
3. [Arkitekturskisse](#3-arkitekturskisse)
4. [Utvalgt detaljdesign](#4-utvalgt-detaljdesign)
5. [MVP og demonstrasjonskjøring](#5-mvp-og-demonstrasjonskjøring)
6. [Vedlegg og referanser](#vedlegg-og-referanser)
---
 
## 1 Kort statusrapport
 
### Status per uke 42 – 16.10.26
 
Til dato vi har klarte:
 
- å lage GitHub, kodespace og MySQL
- Utvikle Study-Buddy konseptet
- Spesifiser kjernefunksjonalitet: Lag UML-skjema, brukstilfellediagram og brukerhistoriefortellingen
- Test-API-ruter med Postman
<img width="850" height="176" alt="Screenshot 2026-09-20 101136" src="https://github.com/user-attachments/assets/01b2f36a-6041-4080-9194-50110142f07d" />
- Hold ukentlige Scrum-økter og Teams-møter.
- Følg timelisten og oppgaveutviklingen på veikart (Gantt fossefall og Milepaeler),
- Spesifiser funksjonaliteten til front-end interaksjonsdesign i en foreløpig Figma-flyt,
- Sett opp en NodeJS-server med API-ruter,
- Opprettet en innloggings- og registreringsside med sikkerhetshashing og statusmeldinger,
- Test kodeskisser med Code-pen for front-end HTML, CSS, JS
- Definere API-ruter
- Sett opp et databaseskjema og legg inn testdata basert på en mal; utdyp kilde, tilpasninger og grundig testing
- Etabler webutviklingsarbeidsflyt fra VS Code til Git Repository
- Opprette individuelle dev miljoene (codespace eller noe koblet til MySQL/phpMyAdmin)
- Lever brukertestbar prototye i Figma og kodet MVP-landingsside med skjemabasert sesjonsopprettelse og front-end skjerm baserte CRUD
- Reflekter over individuelle bidrag og teamets utviklingsprosess, inkludert utført arbeid, utestående oppgaver og neste steg
### 1.1 Utviklingsmiljø og valgte teknologier 
 
> *[Lokalt miljø, GitHub, Node.js, database, front-end og begrunnelse for valgene.]*
 
Node.js – et kjøremiljø "runtime" for JavaScript på serversiden – muliggjør asynkron, ikke-blokkerende behandling for effektive webapplikasjoner. Fordeler er at vi kan bruke JavaScript på serversiden og front-end med samme sprak for front-end og back-end prosessing.
 
NodeJS innebærer asynkront og ikke-blokkerende prosessing som er effektiv og skalerbart for ruting og utvikling av web/API-er, og middleware for modulær behandling av forespørsler.
 
CRUD-operasjoner kan initieres fra ulike lag, men bør sentraliseres i Node.js-API-et på backend-siden for å sikre konsistens, validering, sikkerhet og dataintegritet.
 
### 1.2 Implementert kjernefunksjonalitet 
 
#### Registrering
 
Registreringen funker og kan demonstreres. En bruker kan registrere seg via skjemaet på forsiden. Frontend sender passord og epost som JSON til `POST /api/auth/register`. Serveren validerer at begge er fylt ut, genererer ett tilfeldig salt for hver bruker og hasher passordet med scrypt. Salt og hash lagres sammen i kolonnen `passord` i tabellen `studenter` i MySQL. Passordet lagres aldri i klartekst. E-postadresser har en `UNIQUE` begrensing i databasen og forsøk på å lagre samme epost to avvises med en tydelig feilmelding http 409. Brukernavnet utledes foreløpig fra e-postadressen.
 
#### Innlogging
 
Innlogging funker og kan demonstreres. En bruker kan logge seg inn via skjemaet på forsiden. Frontend sender passord og epost som JSON til `POST /ap/auth/login`. Serveren finner eposten i databasen og hvis ikke sender den en feil melding som sier at det er enten feil email eller passord. Hvis e-posten finnes i databasen så brukes salten til den hashet passordet lagret i databasen til å hashe den passordet brukeren skrev og hvis de matcher så blir de logget inn, ellers så sendes samme feilmelding som i sted.
 
#### Brukerroller
 
**Student:**
Standardrollen for alle som registrere seg. Kan søke etter, bli med i og forlate studieøkter og opprette egne.
 
**Vert:**
Ikke en kontotype, men en rolle per studieøkt. Den som oppretter en økt er vert for akkurat den økten og kan redigere, avlyse, avslutte, godta eller avslå forespørsler og overføre vertskapet. Samme person kan være vert i en økt og vanlig deltaker i en annen.
 
**Admin:**
Kontotype for moderering, for eksempel å fjerne brukere eller økter og håndtere rapporterte brukere
 
#### Gruppedannelse med CRUD
 
### 1.3 Scrum og Scrumboard
 
> *[Sprintlengde, oppgaver, ansvar, møter og hvordan tavlen brukes.]*
 
Vi har organisert arbeidet etter Scrum, med sprinter på én uke. Ved starten av hver sprint fordeler vi oppgavene ut fra gruppemedlemmenes tidligere arbeid og ansvarsområder. Omfanget av hver sprint justeres etter hvor mye vi fikk gjennomført i forrige sprint.
 
Hovedansvaret er fordelt slik: Beab er Scrum Master og har ansvar for databasen. Som Scrum Master har Beab blant annet ansvar for Scrum-boardet, planlegging av møter og administrativ oppfølging. Ife har hovedansvar for backend og for kommunikasjonen mellom frontend, backend og database, samt sammenkoblingen mellom disse. Art har hovedansvar for frontend, UI-design og den visuelle utformingen av løsningen. Samtidig bidrar alle på tvers av fagområdene ved behov, og alle deltar i arbeidet med rapporter og dokumentasjon.
 
Sprintmøtene varer vanligvis mellom én og to timer. Her fastsetter vi målet for neste sprint, avklarer hvilke arbeidsoppgaver som skal gjennomføres, og går gjennom eventuelle utfordringer fra forrige sprint. I tillegg holder vi et oppfølgingsmøte omtrent midt i sprinten, som regel på søndager, med en varighet på mellom 30 minutter og én time. Formålet med dette møtet er å vurdere fremdriften, avklare om noe må justeres, og fange opp om noen trenger hjelp.
 
Scrum-boardet gir oversikt over arbeidsoppgaver og fremdrift i prosjektet. Hver arbeidsoppgave opprettes som et eget issue i GitHub, som deretter tildeles en ansvarlig og flyttes mellom kolonnene på boardet. **Product Backlog** inneholder oppgavene og funksjonene som skal gjennomføres i løpet av prosjektet, mens **To Do** viser oppgavene som er valgt ut for den aktuelle sprinten. Når arbeidet med en oppgave starter, flyttes den til **In Progress**. Deretter går den videre til **Testing** for kontroll og gjennomgang, og ferdige oppgaver flyttes til **Done**. Vi bruker også *labels* til å kategorisere oppgavene etter blant annet tema, estimert tidsbruk og prioritet.
 
### 1.4 Timebruk og framdrift
 
> *[Timer per aktivitet eller sprint, avvik fra plan og neste milepæl.]*
 
I starten gikk mye av tiden til planlegging og til å bli enige om hva vi skulle utvikle. Vi samlet inn relevant informasjon og data, som vi bearbeidet og presenterte gjennom blant annet diagrammer og modeller. Vi la også vekt på å etablere en god arbeidsstruktur ved å sette opp Scrum og konfigurere GitHub for å gjøre samarbeidet enklere.
 
Underveis oppstod det noen avvik fra planen. Det tok lengre tid enn forventet å komme i gang med utviklingen, og i perioder var kommunikasjonen i gruppen mangelfull, slik at vi ikke alltid hadde felles forståelse av oppgavene. Dette påvirket framdriften, og de siste ukene før statusrapporten har derfor gått mye til utvikling for å ta igjen etterslepet og få en fungerende programvare.
 
Timebruken har økt i takt med at prosjektet har gått fra planlegging til utvikling. I starten brukte hvert gruppemedlem omtrent 3–6 timer per sprint, mens det i de siste sprintene har vært omtrent 6–10 timer per sprint.
 
En del av tiden har gått til møter og til å avklare oppgaver og beslutninger som ikke ble kommunisert tydelig nok tidligere. Dette har gitt noe ekstra arbeid senere i prosjektet, men har vist oss hvor viktig tydelig kommunikasjon og dokumentasjon mellom sprintene er, og at bedre avklaringer kunne ha redusert noe av tidsbruken.
 
![Timebruk per sprint](images/timebruk.png)
 
### 1.5 Utfordringer og tiltak 
 
> *[Tekniske og organisatoriske utfordringer, løste problemer og åpne blokkeringer.]*
 
#### Beab
 
- Vi har vært flinke til å planlegge prosjektet og visualiserer hvordan vi ønsker sluttproduktet skal se ut, men ikke like god på å starte utvikling og produsere produktet. 
- Utfordring med utviklingen kommer hovedsakelig fra dårlig kommunisering mellom gruppemedlemmer, der hvor enten viktigheten av oppgaver ikke har vært klargjort nok, eller fordelingen i seg selv har vært litt skjev.
- Dette førte også til et litt ustrukturert repo i GitHub, som gjør det vanskeligere å sette i gang videre med utvikling av de neste funksjonalitetene.
- Vi har satt oss ned og blitt enige at vi skal ha bedre kommunikasjon og samsvar mellom oppgaver, spesielt forholdet mellom frontend og backend, samtidig som et mer strukturert utviklingsmiljø.
 
#### Ife
 
- Rammeverk var noe som vi var litt usikre på, Express var installert i `package.json`, og det lå en server fil med Express selv om vi hadde egentlig planlagt å bruke ren http. Til slutt så avtalte vi at vi skulle kun bruke ren http som betyr at vi leser forespørsel data fra strømmen selv og håndterer ruting manuelt.
- Noen beslutninger og endringer ble ikke alltid tydelig kommunisert i gruppen. Det førte til at backend og frontend noen ganger bygget på ulike antakelser.
- Backend arbeidet med autentisering, hashing og rå http som var nytt for meg og det tok mer tid enn estimert.
- Emnet går bare dette semesteret så vi har valgt å prioritere en fungerende MVP framfor omfattende planlegging.

#### Art
 
Jeg er enig i at tidsforpliktelse er avgjørende. Det tar ofte ødeleggende lang tid a handtere feil i pakkeinstallasjoner og kodespace. Og for a lære nye kodekonvensjoner og programmeringsspråk, Jeg vet av erfaring at det tar tid a forstå koding og arbeidsflyt. Selvfølgelig handler det om mer enn bare filstruktur. Likevel tror jeg at vi startet med et bredt utvalg av verktøy og metoder for a bidra. Jeg tror vi på dette stadiet bedre kan forstå behovet for mer design task flows, wireframes, og ER diagram f.eks. for a planlegge interaksjoner eller ‘visninger’ av dataene.

<img width="715" height="232" alt="task flow" src="https://github.com/user-attachments/assets/1fc73a23-7279-42d5-9ef5-15aad83ef711" />

 
Det har alltid vært noe a gjøre, enten det er a skrive, lage et diagram, kode en skisse, med Code-Pen, tegne en wireframe, kartlegge datarelasjoner i en UML eller ER diagram, lage et brukstilfelle diagram (use-case) eller en narrativ. Vi kunne presentere resultatene til den spørreundersøkelsen, planlegge brukervennlighetstesting, dokumentere prosjekt milepæler, lære mer om kodefunkjonalitet som CRUD eller illustrere en databehandlingsoperasjon. Hver dev eller web-utvikler bor kunne vise resultatene av sin innsats den sist uke på hvert scrum- oppmøte på torsdager, og de må være ansvarlig for a dokumentere det til de andre i teamet. Vi bor øve på a komme frem til noe til leverbar for produktet hver uke. Na har vi en dataoppsett a jobbe med.… men visningen og relasjonene vi ønsker a presentere for brukeren av Study Buddy krever mer vurdering for vi koder den ut.
 
---
 
## 2 Kravspesifikasjoner
 
> *Omfang: Nummerer kravene slik at de kan spores til implementering og test.*
 
### 2.1 Formål og avgrensning
 
> *[Målgruppe, behov, systemets grenser og forutsetninger.]*
 
#### Formål
 
Study Buddy skal gjøre det enkelt for studenter å finne andre som jobber med samme emne på campus, og å opprette eller bli med i studieøkter med angitt emne, tid, sted og antall plasser. Målet er å hjelpe studenter å etablere nye studierelasjoner på tvers av eksisterende vennekretser.
 
#### Målgruppe
 
Studenter ved NTNU i Gjøvik. Spesielt nye studenter og studenter som ikke deltar mye på sosiale arrangementer, og de som ofte studerer alene.
 
#### Behov
 
Mange studenter bruker lange timer på selv studie uten å vite hvem andre som jobber med samme emne. Å studere sammen øker forståelse og motivasjon, men det finnes få verktøy på NTNU som hjelper en å finne studiepartnere utenfor vennekretsen. Systemet dekker dette behovet ved at brukere kan.
 
- Registrere seg og logge inn
- Opprette og adminstrere studieøkter som vert
- Søke etter og filtrere økter, for eksempel på emne
- Sende forespørsel om å bli med i og forlate økter
- Se hvor økten foregår i campus
#### Systemets grenser
 
Dette er en prototype (MVP) som viser kjernefunksjonene.
 
- Ingen kobling til StudentWeb eller Canvas eller andre systemer med studentdata
- Ingen Feide innlogging, brukere autentiseres med egen e-post og passord
- Mobil first webapplikasjon ikke en native app
#### Forutsetninger
 
- Brukerne har tilgang til en nettleser på mobil eller pc
- Brukerne oppgir riktig e-post og velger selv hvilke økter de vil delta i
#### Spørreundersøkelse
 
[Studievaner ved NTNU Gjøvik – Fill out form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=cgahCS-CZ0SluluzdZZ8BSAv8JhZSzZGhf_gBdLGNapUMEZYR1QxSEhIMkZCRDMzWTlIMVlYRENJUi4u)
 
Vi kjørte en undersøkelse for å se hva folk tenkte om ideen, og om det var noen studenter som hadde brukt appen. Vi fikk tilbake ca. 10 svar og 60% svarte at de studerer ofte alene og 50% svarte at det var enten vanskelig eller middels vanskelig å finne folk å jobbe med.
 
### 2.2 Aktører og brukerroller
 
> *[Beskriv student, administrator og eventuelle andre roller og deres rettigheter.]*
 
(Vert, bruker, admin, student) (Kanskje use case diagram her (2.6))
 
### 2.3 Funksjonelle krav
 
- Registrere bruker
- Logge inn
- Håndtering av brukerroller
- Opprette, lese, endre og slette sessions
- Se hvem som skal delta
Den overordnede arkitekturen ble definert tidlig på grunn av systemets funksjonelle og operasjonelle krav. Losningen består av en front-end, en back-end på NodeJS serveren og en database (i SQL) for databehandling.
 
### 2.4 Operasjonelle og ikke-funksjonelle krav
 
> *[Tilgjengelighet, ytelse, nettleserstøtte, datalagring, vedlikehold og drift. Angi målbare kriterier der det er mulig.]*

#### Tilgjengelighet

Study Buddy skal utvikles som en mobilapplikasjon som er tilpasset bruk for telefoner. Applikasjonen skal være brukervennlig som skal fungere på ulike skjermstørelser. Målet er at studenter enklere skal bruke applikasjonen til å opprette, delta og finne studieøkter.

#### Ytelse

Systemet skal kunne håndtere forespørsler uten å ha unædvendige lange ventetider. Operasjoner som innlogging, registrering, henting av studieøkter osv. bør normalt ha en responstid på 2-5 sekunder.

#### Datalagring

Brukeropplysninger og informasjon om studieøkter skal bli lagret i en relasjonell database. Det blir brukt MySQL/MariaDB for dette foreløpig. Databasen skal sikre at informasjonen beholdes, selv om Node.js serveren startes på nytt.


#### Vedlikehold

Systemet skal ha en struktur som gjør det mulig å videreutvikle funksjonaliteten. Frontend, backend og database skal tydelig ha en fordeling som gjør det enkelt med oversikt. Prosjektet blir utviklet i Github, der hvor all koding, samarbeid og dokumentasjon av endringer.

#### Drift

I utviklingsfasen kjøres applikasjon enten i GitHub Codespaces, eller på et lokalt utviklingsmiljø. Backend kjøres på Node.js og kommuniserer med databasen. Systemet skal håndtere ugyldige forespørsler og databasefeil, slik at en feilaktig forespørsel ikke fører til systemfeil. 
 
### 2.5 Sikkerhetskrav
 
> *[Autentisering, autorisasjon per rolle, passordlagring, inputvalidering, sesjoner, persondata og feilhåndtering.]*
 
#### Autentisering
 
Brukere registrerer seg og logger inn med e-post og passord via `POST /api/auth/register` og `POST /api/auth/login`. Ved innlogging slår serveren opp brukeren på e-post og sammenligner passordet med den lagrede hashen. Ved feil svarer serveren alltid med samme melding og statuskode (401), uavhengig av om e-posten eller passordet var feil, slik at en angriper ikke kan finne ut hvilke e-poster som er registrert.
 
#### Passordlagring
 
Passord lagres ikke i klartekst. Hver bruker får et tilfeldig salt, og passordet hashes med scrypt. Salt og hash lagres sammen i kolonnen `passord`. Ved innlogging brukes det lagrede saltet på nytt, og hashene sammenlignes med `crypto.timingSafeEqual` for å unngå timing-angrep.
 
#### Sesjoner
 
Ved vellyket innlogging lager serveren et tilfeldig token (32 byte) som lagres i minnet på serveren og sendes til nettleseren som en cookie med `HttpOnly`. Cookien kan dermed ikke leses av JavaScript på siden. Sesjonene ligger i minnet, så alle blir logget ut nåt serveren restarter. Planlagt forbedring er å lagre dem i en egen databasetabell. For å unngå forveksling med studieøkter kaller vi dette «innloggingsøkter».
 
#### Inputvalidering
 
Serveren avviser ugyldig JSON og manglende e-post eller passord (400). Alle databasespørringer bruker parameteriserte spørringer (`?`), som beskytter mot SQL-injeksjon. Validering av e-postformat og passordlenge er ikke gjennomført ennå.
 
#### Persondata
 
Vi lagrer e-post, brukernavn (utledet fra e-posten) og passordhash. Databasen har en visning, `registrerte_brukere`, som utelater passordet. Applikasjonen kjører foreløpig over http, så innloggingsdata sendes ukryptert. Ved en reell lansering må må HTTPS brukes, og cookien må få `Secure`-flagget.
 
#### Feilhåndtering
 
Serveren svarer med JSON og riktig statuskode:
 
| Statuskode | Betydning |
|---|---|
| 400 | Ugyldig input |
| 401 | Feil innlogging |
| 409 | E-post som allerede er i bruk |
| 500 | Serverfeil |

<p>En feilaktig forespørsel skal ikke kunne få serveren til å kræsje</p>
<h3>2.6 Use case narrativ og diagram</h3>
<h4>Use case story 1 (Ife): Andrea joins a study session</h4>
<p><em>It's Thursday afternoon and Andrea is working on an algmet problem due on Monday. She’s stuck on a problem, but she knows that she will get through it faster with somebody else, but all her friends are busy. She opens Study Buddy.</em></p>
<p><em>She has already used the app before, so she just needs to login on a simple log in screen. Email and password fields, a log in button and a smaller forgotten password link underneath. She enters her credentials, and the app shows a loading screen while it verifies against the backend and then takes her to a home tab.</em></p>
<p><em>The home tab shows her planned sessions and right now it’s empty. There is light grey empty state message that says, “No sessions yet” and a + button. At the bottom of the screen, she sees three tabs Home, Sessions and settings. Since she wants to find a session, she hops over to the sessions tab.</em></p>
<p><em>This tab shows a scrollable list of the active sessions happening right now, each one showing the course code, a short title, and how many spots are filled. At the top there is a filter where she can narrow down the list by subject. She sets the filter to IDATG2102 and the list updates to show only algmet sessions. She sees a session that has 3/6 members and taps on it and sees the names of those in it along with an avatar/profile picture and a request to join button.</em></p>
<p><em>A request is sent to the host while on Andrea’s screen it shows disables the button and shows “Pending”, the host accepts the request, and Andrea gets a notification/pop up that the request has been approved and which room the session is in. The session now shows in Andrea’s home tab.</em></p>
<p><em>Another day Andrea wants to host her own study session for a different course, Operativ Systemer, since she couldn’t find one to join. She goes to the home tab and taps the + button. A form appears asking for subject/course from a searchable dropdown menu, location, date and time, max participants and a description which is optional. The session immediately appears on her home tab and everyone else’s sessions tab.</em></p>
<img width="1920" height="1080" alt="use case" src="https://github.com/user-attachments/assets/9dbbcef3-9f98-4501-92f8-8080152edfcc" />

<p>Use case-diagram</p>
<h3>2.7 Domenemodell</h3>
<blockquote>
<p><em>[Sett inn UML domenemodell med begreper, relasjoner og kardinalitet, for eksempel Bruker, Gruppe og Medlemskap.]</em></p>

<img width="649" height="368" alt="UMLStudyBuddy2026-09-29" src="https://github.com/user-attachments/assets/c3712049-12d0-4e8c-b79a-ef0a5da25e19" />

</blockquote>
<p>Domenemodellen beskriver de viktigste entitetene, database attributene og relasjonene mellom dem. Databasedesiget implementerer modellen gjennom et relasjonelt databaseskjema som består av fem SQL tabeller.</p>
<p>UML modellen og det relasjonelle schemaet representerer ulike aspekter av systemet. UML modellen beskriver domenets klasser, attributer og relasjonene mellom klassene. Det relasjonelle skjemaet beskriver hvordan disse elementene implementeres i databasen gjennom kolumner, knokkler, og begrensninger.</p>
<p>UML domenemodell</a></p>
<p>Det kan viedere utforske med en ER –digram (Entity-relationship diagram) for a beskrive de ulike entitetine og hvilken relasjoner skal utformes på skjermen.</p>
<img width="301" height="290" alt="ER" src="https://github.com/user-attachments/assets/6898d06f-e2aa-4744-9cfb-481e0925ce92" />

<h3>2.8 Prioritering og akseptansekriterier</h3>
<blockquote>
<p><em>[Marker MVP-krav og beskriv hvordan hvert sentrale krav verifiseres.]</em></p>
</blockquote>
<p>MVP-en presenteres gjennom to komplementære prototyper. en interaktiv Figma-prototype spesifiserer foreslåtte brukerflyter (UX/UI), og en funksjonell kodeprototype som demonstrerer sikker innlogging og registrering, NodeJS-serverkobling, og en live databasekobling med verifiserte API-endepunkter til et sett SQL-tabeller. Server funksjonalitet var verifisert med bruk av Postman.</p>
<hr>
<h2>3 Arkitekturskisse</h2>
<blockquote>
<p><em>Omfang: ca. 2–3 sider. Skill mellom arkitekturforslag og det som er implementert.</em></p>
</blockquote>
<h3>3.1 Systemkontekst og klient–tjener</h3>
<blockquote>
<p><em>[Beskriv nettleserklient, Node.js applikasjon, database og eventuelle eksterne datakilder.]</em></p>
</blockquote>
<p>Vi bruker serverbasert databehandling for vår NodeJS app, det inkluderer også validering av innsendte data, bruker autentisering, tilgangsrettigheter, og sikker datalagring med encryptert og hashet passord. Nettleseren front-end kan presentere form spesifikasjoner, men NodeJS server kode validerer forespørsler og handhever tilgangsrettigheter. Et eksempel en innlogget bruker kan redigere bare egne sine profil, eller de med ‘kollokvie-vert’ status kan opprette en study-session.</p>
<p>Eventuell utplassering av appen det kreves HTTPS beskyttelse av koblingen mellom nettleser og serveren. I denne arkitekturen systemkonteksten betyr web-appens back-end ansvar (I stedet for Windows SYSTEM tilgang, f.eks...)</p>
<h3>3.2 UML arkitekturdiagram</h3>
<blockquote>
<p><em>[Sett inn komponentdiagram og eventuelt deployeringsdiagram som viser moduler, grensesnitt og kjøring på maskinvare.]</em></p>
</blockquote>
<p>UML arkitekturdiagram</a></p>
<h3>3.3 Modulstruktur og ansvar</h3>
<blockquote>
<p><em>[Frontend, API/ruter, autentisering, grupper, datatilgang. Beskriv høy sammenheng og tydelige avhengigheter.]</em></p>
</blockquote>
<p>Klient –side front-end tolker og viser DOM elementer gjennom HTML og CSS på skjerm. Nettleseren tolker HTML for a bygge DOM, CSS beskriver stiler og visuell utforming, mens JavaScript kjører for a handtere interaktive atferd og oppdatere DOM.</p>
<p>Oppdattering av DOM blir uttrykt som innhold på front-end som forskjellige roller (admin, vert, bruker, student) har tilgang til. Også DOM blir oppdatert med ny kalander baserte studieøkter i en front-end CRUD (Create, Read, Update, Delete) format. En vert kan utfylle en HTML-form der de CREATE en studie-session som er sendt som en POST med HTTP protokoll til databasen der den er lagret. Når siden er oppfrisket det nås nye studieøkter med en GET metode. På den “Aktive Sessions Side” blir UPDATE vist. En vert kan også oppdatere detaljer, eller fjerne DELETE en Study Buddy kalanderhendelse elle studie økt.</p>
<p>Responsive oppsett med CSS Flexbox tilpasser grensesnittet til ulike skjermstørrelser og starter fra et mobilt utgangspunkt.</p>
<h4>Grupper</h4>
<h3>3.4 Arkitekturmønstre og domenedesign</h3>
<blockquote>
<p><em>[Beskriv klient–tjener, frontend og backend, og hvordan domenebegrepene gjenspeiles i modulene.]</em></p>
</blockquote>
<p>Klient-tjener kjør i brukerens nettleser, ellers (eventuelt) som en installert app. Det inkluderer UI, handtering form input, sending av forespørsler til Node.js serveren, og visning av respons(svar). En progressive web app (PWA) også kan gjør ting effektivt med caching av bilder og lokal lagring av bruker preferanser.</p>
<h3>3.5 Kjøring og drift</h3>
<p>Node.js serveren kjører på serveren, mens klientside HTML, CSS og JavaScript kjører i nettleseren. En SQL-database kjører som en separat tjeneste, koblet til via Node. Js serveren. En stor del av fordelen for <strong>NodeJs</strong> er asyncron prosessing som betyr mindre venting og effektiv nettverkskommunikasjon.</p>
<p>Tilgangskontroll også håndteres på serversiden, derfor sensitive opplysninger ikke eksponeres i nettleseren.</p>
<img width="781" height="516" alt="server" src="https://github.com/user-attachments/assets/086b1446-fdda-4030-8b0d-c96703563c52" />

<p>I utviklingsmiljøet: Node.js og databasen kjører i Github; <strong>codespaces</strong>, cloud-basert utviklingsmiljø. Nettleseren kobler til Node.js via en videresendt port (f.eks. Port:3000 for nettleser og Port:8080 for MyPhpAdmin).</p>
<p>I tilfellet <strong>XAMPP</strong> kjører databasen lokalt på utviklerens PC. NodeJS kjører uavhengig på PC-en.</p>
<h3>3.6 Tilgangsstyring og observasjon</h3>
<blockquote>
<p><em>[Beskriv kontroll av brukerroller, logging, feilhåndtering, konfigurasjon og enkel driftsovervåking.]</em></p>
</blockquote>
<p><strong>Autentisering</strong> systemet toggler mellom registrering som oppretter nye brukere, mens login verifiserer registrerte brukere når de logger inn. Begge deler bruker security hashing.</p>
<p>Front-end <strong>autorisasjon</strong> skal kunne behandle tilgang til innhold og funksjonalitet inne i appen.
Vi spesifiserer for vert, admin, studenter, og gruppe- deltaker roller eller status.</p>
<hr>
<h2>4 Utvalgt detaljdesign</h2>
<blockquote>
<p><em>Omfang: ca. 1–2 sider. Velg én sentral del, for eksempel gruppedannelse.</em></p>
</blockquote>
<p>En sentral del av denne fasen av prosjektet er vært a etablere en avtalt webutviklings, utviklingsarbeids- og team prosess. Dette er spesielt viktig fordi vi har fulgt ulike progresjoner i studie- og arbeidslivet og har varierte ferdigheter innen programmering og koding. Med dette i bakhodet, har vi gjort en spesiell innsats for a vurdere verktøy og utviklingsarbeidsflyt i Git-prosjektrepositoriet og kodebasen.</p>
<p>Selv om vi har identifisert spesialiseringsomrader for a veilede oppgavedelegering, er hvert teammedlem også interessert i a utvikle bedre ferdigheter innen fullstack-utvikling, inkludert front-end, back-end og server-side programmering. Vare felles læringsmål omfatter også prosjektledelse, interaksjonsdesign, UX/UI og tjenestedesign, med vekt på mobil først design i en web app.</p>
<h3>4.1 Database og datamodell</h3>
<blockquote>
<p><em>[Tabeller, nøkler, relasjoner og relevante begrensninger.]</em></p>
</blockquote>
<p>Innhold i studenter-tabellen, hentet via MariaDB i terminalen</a></p>
<p><a href="https://claude.ai/chat/images/bruker-tabell-struktur.png">Figur X. MariaDB/SQL i GitHub Codespaces terminal viser strukturen til "Study Buddy" bruker-tabell.</a></p>
<p><em>Figur X. MariaDB/SQL i GitHub Codespaces terminal viser struktuen til "Study Buddy" bruker-tabell.</em></p>
<h3>4.2 API-struktur</h3>
<p>MariaDB brukes som database server i GitHub kodebasen. Den tilbyr god kompatibilitet med SQL syntaksen, protokollene, og Node.js MySQL driverne for arbeidet vart; derfor vi enda behandle prosjektets databaseløsning som MySQL-kompatibel SQL. phpMyAdmin er ikke en annen database; det forklares snarere som en nett-baserte administrative grensesnitt som brukes for visning og til administrere MariaDB/MySQL databasen. Derfor, MariaDB, MySQL-verktøy, og phpMyAdmin fungerer som komponenter i det samme database oppsettet i stedet for tre forskjellige databaser valg.</p>
<p>Databaseløsningen for “Study Buddy” kode-prototypen er distribuerte i hver sine utvikler-stasjonene. Selv om det finnes noen alternativene for hvordan hver utvikler (dev) skal opprette verktøyene på sine egne PC-er, men MySQL og tabell-strukturene blir spesifisert til felles.</p>
<p><a href="https://claude.ai/chat/images/phpmyadmin-tabeller.png">Tabellene i study_buddy-databasen i phpMyAdmin</a></p>
<blockquote>
<p><em>[Metode, endepunkt, tilgangskrav, forespørsel og svar for valgte operasjoner.]</em></p>
</blockquote>
<h3>4.3 Brukergrensesnitt og objektorientert design (UI/UX og interaksjonsdesign)</h3>
<blockquote>
<p><em>[Viktige skjermbilder, flyt, validering og relevante klasser eller moduler.]</em></p>
</blockquote>
<p><a href="https://claude.ai/chat/images/figma-flow.png">Figma-prototype av brukerflyten</a></p>
<p>Høy fidelitet, brukertestbar prototype “flows” er forberedt for viedere utvikling av flyt og oppforsel av knapp og varierte front-end funksjoner. Vi bruker Figma for enkel front-end spesifisering av layout i app prototypen, og Code Pen for kodet testing HTML, CSS, JavaScript sketches. Det er en del av design prossessen som ligger ofte før Front-End. Vi starter uansett med noen tekiske og operasjonelle krav, og demonstrere interaksjoner og UI design, typografi, farger, utseeende skjermer og kan begynne a teste logic til burker navigering.</p>
<p>En typisk flytt i det front-end design prossessen utvikles gjennom:</p>
<ol>
<li>Definisering av operasjonell krav samt med en god idee om hvem brukere er (brukerhitorier eller scenarioer).</li>
<li>Wireframes, use-case diagramer</li>
<li>UI design og protyping (Figma flows).</li>
<li>Bruker testing, og eventuellt</li>
<li>Utvikling i kode: Imlementert i HTML, CSS, JS, og backend kode.</li>
</ol>
<p>Arkitekturen var er delt mellom front-end, backend og server side processing. (Vanligvis kan vi katagorisere server-side process som back-end, men vi ser dem for tiden i system skjema kontekst.) Front-end handterer brukergrensesnitt i nettleseren, mens server-side prossessing pa serveren handterer kommunikasjon med databasen.</p>
<p>Vi planlegger eventuell brukertesting i siste del av oktober.</p>
<hr>
<h2>5 MVP og demonstrasjonskjøring</h2>
<blockquote>
<p><em>[Angi hvilke funksjoner som faktisk kan kjøres ende til ende. Beskriv testbrukere/roller, nødvendige oppstartsdata og stegene: registrering eller innlogging → opprette gruppe → vise gruppe → endre gruppe → slette gruppe. Oppgi kjente begrensninger.]</em></p>
</blockquote>
<ul>
<li>Registrer en ny bruker og logg in med en hashet passord som lagres pa SQL databasen.</li>
<li>Som autentisert vert bruker kan utfylle en studie okt kollokviegruppe som vises i en front-end CRUD som en ‘studie session’ card, eller kallander oppsumering. (koden er</li>
</ul>
<hr>
<h2>Vedlegg og referanser</h2>
<ul>
<li><strong>Figma-flow:</strong> <a href="https://www.figma.com/proto/z56jzqN8cyImzh97Dt1g7R/Study-Buddy?node-id=2-1443&amp;starting-point-node-id=2%3A1443&amp;t=hLZKoLB60qvTSo0o-1">https://www.figma.com/proto/z56jzqN8cyImzh97Dt1g7R/Study-Buddy?node-id=2-1443&amp;starting-point-node-id=2%3A1443&amp;t=hLZKoLB60qvTSo0o-1</a></li>
<li>Hahn, E. M. (2016). <em>Express in action: Writing, building, and testing Node.js applications.</em> Manning Publications.</li>
</ul></body></html># Prosjektstatusrapport

| | |
|---|---|
| **Prosjekt** | Study Buddy |
| **Gruppe** | Ifeoluwa Ayanfeoluwa Oyetoyan, Beab Tesfaye, Art Jørstad Olson |
| **Dato** | 16.10.2026 |
| **Versjon** | 1.0 |
| **Repository og demonstrasjon** | <https://github.com/beabt05/Integrasjonsprosjekt-Gr.14> |

Denne malen samler status, krav, arkitektur, detaljdesign og MVP.

## Innhold

1. [[Kort statusrapport](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#1-kort-statusrapport)](#1-kort-statusrapport)
2. [[Kravspesifikasjoner](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#2-kravspesifikasjoner)](#2-kravspesifikasjoner)
3. [[Arkitekturskisse](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#3-arkitekturskisse)](#3-arkitekturskisse)
4. [[Utvalgt detaljdesign](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#4-utvalgt-detaljdesign)](#4-utvalgt-detaljdesign)
5. [[MVP og demonstrasjonskjøring](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#5-mvp-og-demonstrasjonskj%C3%B8ring)](#5-mvp-og-demonstrasjonskjøring)
6. [[Vedlegg og referanser](https://claude.ai/chat/b0d79866-bb18-4e55-80c6-cf018d1e35b6#vedlegg-og-referanser)](#vedlegg-og-referanser)

---

## 1 Kort statusrapport

### Status per uke 42 – 16.10.26 (Ife, Beab, Art)

Til dato vi har klarte:

- å lage GitHub, kodespace og MySQL
- Utvikle Study-Buddy konseptet
- Spesifiser kjernefunksjonalitet: Lag UML-skjema, brukstilfellediagram og brukerhistoriefortellingen
- Test-API-ruter med Postman
<img width="850" height="176" alt="Screenshot 2026-09-20 101136" src="https://github.com/user-attachments/assets/f2418337-a5e2-4882-8a1a-d298f8f084fe" />

- Hold ukentlige Scrum-økter og Teams-møter.
- Følg timelisten og oppgaveutviklingen på veikart (Gantt fossefall og Milepaeler),
- Spesifiser funksjonaliteten til front-end interaksjonsdesign i en foreløpig Figma-flyt,
- Sett opp en NodeJS-server med API-ruter,
- Opprettet en innloggings- og registreringsside med sikkerhetshashing og statusmeldinger,
- Test kodeskisser med Code-pen for front-end HTML, CSS, JS
- Definere API-ruter
- Sett opp et databaseskjema og legg inn testdata basert på en mal; utdyp kilde, tilpasninger og grundig testing
- Etabler webutviklingsarbeidsflyt fra VS Code til Git Repository
- Opprette individuelle dev miljoene (codespace eller noe koblet til MySQL/phpMyAdmin)
- Lever brukertestbar prototye i Figma og kodet MVP-landingsside med skjemabasert sesjonsopprettelse og front-end skjerm baserte CRUD
- Reflekter over individuelle bidrag og teamets utviklingsprosess, inkludert utført arbeid, utestående oppgaver og neste steg

### 1.1 Utviklingsmiljø og valgte teknologier (Art)

> *[Lokalt miljø, GitHub, Node.js, database, front-end og begrunnelse for valgene.]*

Node.js – et kjøremiljø "runtime" for JavaScript på serversiden – muliggjør asynkron, ikke-blokkerende behandling for effektive webapplikasjoner. Fordeler er at vi kan bruke JavaScript på serversiden og front-end med samme sprak for front-end og back-end prosessing.

NodeJS innebærer asynkront og ikke-blokkerende prosessing som er effektiv og skalerbart for ruting og utvikling av web/API-er, og middleware for modulær behandling av forespørsler.

CRUD-operasjoner kan initieres fra ulike lag, men bør sentraliseres i Node.js-API-et på backend-siden for å sikre konsistens, validering, sikkerhet og dataintegritet.

### 1.2 Implementert kjernefunksjonalitet (Ife)

#### Registrering

Registreringen funker og kan demonstreres. En bruker kan registrere seg via skjemaet på forsiden. Frontend sender passord og epost som JSON til `POST /api/auth/register`. Serveren validerer at begge er fylt ut, genererer ett tilfeldig salt for hver bruker og hasher passordet med scrypt. Salt og hash lagres sammen i kolonnen `passord` i tabellen `studenter` i MySQL. Passordet lagres aldri i klartekst. E-postadresser har en `UNIQUE` begrensing i databasen og forsøk på å lagre samme epost to avvises med en tydelig feilmelding http 409. Brukernavnet utledes foreløpig fra e-postadressen.

#### Innlogging

Innlogging funker og kan demonstreres. En bruker kan logge seg inn via skjemaet på forsiden. Frontend sender passord og epost som JSON til `POST /ap/auth/login`. Serveren finner eposten i databasen og hvis ikke sender den en feil melding som sier at det er enten feil email eller passord. Hvis e-posten finnes i databasen så brukes salten til den hashet passordet lagret i databasen til å hashe den passordet brukeren skrev og hvis de matcher så blir de logget inn, ellers så sendes samme feilmelding som i sted.

#### Brukerroller

**Student:**
Standardrollen for alle som registrere seg. Kan søke etter, bli med i og forlate studieøkter og opprette egne.

**Vert:**
Ikke en kontotype, men en rolle per studieøkt. Den som oppretter en økt er vert for akkurat den økten og kan redigere, avlyse, avslutte, godta eller avslå forespørsler og overføre vertskapet. Samme person kan være vert i en økt og vanlig deltaker i en annen.

**Admin:**
Kontotype for moderering, for eksempel å fjerne brukere eller økter og håndtere rapporterte brukere

#### Gruppedannelse med CRUD

### 1.3 Scrum og Scrumboard (Beab)

> *[Sprintlengde, oppgaver, ansvar, møter og hvordan tavlen brukes.]*

Vi har organisert arbeidet etter Scrum, med sprinter på én uke. Ved starten av hver sprint fordeler vi oppgavene ut fra gruppemedlemmenes tidligere arbeid og ansvarsområder. Omfanget av hver sprint justeres etter hvor mye vi fikk gjennomført i forrige sprint.

Hovedansvaret er fordelt slik: Beab er Scrum Master og har ansvar for databasen. Som Scrum Master har Beab blant annet ansvar for Scrum-boardet, planlegging av møter og administrativ oppfølging. Ife har hovedansvar for backend og for kommunikasjonen mellom frontend, backend og database, samt sammenkoblingen mellom disse. Art har hovedansvar for frontend, UI-design og den visuelle utformingen av løsningen. Samtidig bidrar alle på tvers av fagområdene ved behov, og alle deltar i arbeidet med rapporter og dokumentasjon.

Sprintmøtene varer vanligvis mellom én og to timer. Her fastsetter vi målet for neste sprint, avklarer hvilke arbeidsoppgaver som skal gjennomføres, og går gjennom eventuelle utfordringer fra forrige sprint. I tillegg holder vi et oppfølgingsmøte omtrent midt i sprinten, som regel på søndager, med en varighet på mellom 30 minutter og én time. Formålet med dette møtet er å vurdere fremdriften, avklare om noe må justeres, og fange opp om noen trenger hjelp.

Scrum-boardet gir oversikt over arbeidsoppgaver og fremdrift i prosjektet. Hver arbeidsoppgave opprettes som et eget issue i GitHub, som deretter tildeles en ansvarlig og flyttes mellom kolonnene på boardet. **Product Backlog** inneholder oppgavene og funksjonene som skal gjennomføres i løpet av prosjektet, mens **To Do** viser oppgavene som er valgt ut for den aktuelle sprinten. Når arbeidet med en oppgave starter, flyttes den til **In Progress**. Deretter går den videre til **Testing** for kontroll og gjennomgang, og ferdige oppgaver flyttes til **Done**. Vi bruker også *labels* til å kategorisere oppgavene etter blant annet tema, estimert tidsbruk og prioritet.

### 1.4 Timebruk og framdrift (Beab)

> *[Timer per aktivitet eller sprint, avvik fra plan og neste milepæl.]*

I starten gikk mye av tiden til planlegging og til å bli enige om hva vi skulle utvikle. Vi samlet inn relevant informasjon og data, som vi bearbeidet og presenterte gjennom blant annet diagrammer og modeller. Vi la også vekt på å etablere en god arbeidsstruktur ved å sette opp Scrum og konfigurere GitHub for å gjøre samarbeidet enklere.

Underveis oppstod det noen avvik fra planen. Det tok lengre tid enn forventet å komme i gang med utviklingen, og i perioder var kommunikasjonen i gruppen mangelfull, slik at vi ikke alltid hadde felles forståelse av oppgavene. Dette påvirket framdriften, og de siste ukene før statusrapporten har derfor gått mye til utvikling for å ta igjen etterslepet og få en fungerende programvare.

Timebruken har økt i takt med at prosjektet har gått fra planlegging til utvikling. I starten brukte hvert gruppemedlem omtrent 3–6 timer per sprint, mens det i de siste sprintene har vært omtrent 6–10 timer per sprint.

En del av tiden har gått til møter og til å avklare oppgaver og beslutninger som ikke ble kommunisert tydelig nok tidligere. Dette har gitt noe ekstra arbeid senere i prosjektet, men har vist oss hvor viktig tydelig kommunikasjon og dokumentasjon mellom sprintene er, og at bedre avklaringer kunne ha redusert noe av tidsbruken.

![[Timebruk per sprint](https://claude.ai/chat/images/timebruk.png)](images/timebruk.png)

### 1.5 Utfordringer og tiltak (Beab, Ife, Art)

> *[Tekniske og organisatoriske utfordringer, løste problemer og åpne blokkeringer.]*

#### Beab

#### Ife

- Rammeverk var noe som vi var litt usikre på, Express var installert i `package.json`, og det lå en server fil med Express selv om vi hadde egentlig planlagt å bruke ren http. Til slutt så avtalte vi at vi skulle kun bruke ren http som betyr at vi leser forespørsel data fra strømmen selv og håndterer ruting manuelt.
- Noen beslutninger og endringer ble ikke alltid tydelig kommunisert i gruppen. Det førte til at backend og frontend noen ganger bygget på ulike antakelser.
- Backend arbeidet med autentisering, hashing og rå http som var nytt for meg og det tok mer tid enn estimert.
- Emnet går bare dette semesteret så vi har valgt å prioritere en fungerende MVP framfor omfattende planlegging.

#### Art (personlig refleksjon om hvor vi står nå)

Jeg er enig i at tidsforpliktelse er avgjørende. Det tar ofte ødeleggende lang tid a handtere feil i pakkeinstallasjoner og kodespace. Og for a lære nye kodekonvensjoner og programmeringsspråk, Jeg vet av erfaring at det tar tid a forstå koding og arbeidsflyt. Selvfølgelig handler det om mer enn bare filstruktur. Likevel tror jeg at vi startet med et bredt utvalg av verktøy og metoder for a bidra. Jeg tror vi på dette stadiet bedre kan forstå behovet for mer design wireframes, og ER diagram f.eks. for a planlegge interaksjoner eller ‘visninger’ av dataene.

Det har alltid vært noe a gjøre, enten det er a skrive, lage et diagram, kode en skisse, med Code-Pen, tegne en wireframe, kartlegge datarelasjoner i en UML eller ER diagram, lage et brukstilfelle diagram (use-case) eller en narrativ. Vi kunne presentere resultatene til den spørreundersøkelsen, planlegge brukervennlighetstesting, dokumentere prosjekt milepæler, lære mer om kodefunkjonalitet som CRUD eller illustrere en databehandlingsoperasjon. Hver dev eller web-utvikler bor kunne vise resultatene av sin innsats den sist uke på hvert scrum- oppmøte på torsdager, og de må være ansvarlig for a dokumentere det til de andre i teamet. Vi bor øve på a komme frem til noe til leverbar for produktet hver uke. Na har vi en dataoppsett a jobbe med.… men visningen og relasjonene vi ønsker a presentere for brukeren av Study Buddy krever mer vurdering for vi koder den ut.

---

## 2 Kravspesifikasjoner

> *Omfang: Nummerer kravene slik at de kan spores til implementering og test.*

### 2.1 Formål og avgrensning (Ife)

> *[Målgruppe, behov, systemets grenser og forutsetninger.]*

#### Formål

Study Buddy skal gjøre det enkelt for studenter å finne andre som jobber med samme emne på campus, og å opprette eller bli med i studieøkter med angitt emne, tid, sted og antall plasser. Målet er å hjelpe studenter å etablere nye studierelasjoner på tvers av eksisterende vennekretser.

#### Målgruppe

Studenter ved NTNU i Gjøvik. Spesielt nye studenter og studenter som ikke deltar mye på sosiale arrangementer, og de som ofte studerer alene.

#### Behov

Mange studenter bruker lange timer på selv studie uten å vite hvem andre som jobber med samme emne. Å studere sammen øker forståelse og motivasjon, men det finnes få verktøy på NTNU som hjelper en å finne studiepartnere utenfor vennekretsen. Systemet dekker dette behovet ved at brukere kan.

- Registrere seg og logge inn
- Opprette og adminstrere studieøkter som vert
- Søke etter og filtrere økter, for eksempel på emne
- Sende forespørsel om å bli med i og forlate økter
- Se hvor økten foregår i campus

#### Systemets grenser

Dette er en prototype (MVP) som viser kjernefunksjonene.

- Ingen kobling til StudentWeb eller Canvas eller andre systemer med studentdata
- Ingen Feide innlogging, brukere autentiseres med egen e-post og passord
- Mobil first webapplikasjon ikke en native app

#### Forutsetninger

- Brukerne har tilgang til en nettleser på mobil eller pc
- Brukerne oppgir riktig e-post og velger selv hvilke økter de vil delta i

#### Spørreundersøkelse

[[Studievaner ved NTNU Gjøvik – Fill out form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=cgahCS-CZ0SluluzdZZ8BSAv8JhZSzZGhf_gBdLGNapUMEZYR1QxSEhIMkZCRDMzWTlIMVlYRENJUi4u)](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=cgahCS-CZ0SluluzdZZ8BSAv8JhZSzZGhf_gBdLGNapUMEZYR1QxSEhIMkZCRDMzWTlIMVlYRENJUi4u)

Vi kjørte en undersøkelse for å se hva folk tenkte om ideen, og om det var noen studenter som hadde brukt appen. Vi fikk tilbake ca. 10 svar og 60% svarte at de studerer ofte alene og 50% svarte at det var enten vanskelig eller middels vanskelig å finne folk å jobbe med.

### 2.2 Aktører og brukerroller

> *[Beskriv student, administrator og eventuelle andre roller og deres rettigheter.]*

(Vert, bruker, admin, student) (Kanskje use case diagram her (2.6))

### 2.3 Funksjonelle krav

- Registrere bruker
- Logge inn
- Håndtering av brukerroller
- Opprette, lese, endre og slette sessions
- Se hvem som skal delta

Den overordnede arkitekturen ble definert tidlig på grunn av systemets funksjonelle og operasjonelle krav. Losningen består av en front-end, en back-end på NodeJS serveren og en database (i SQL) for databehandling.

### 2.4 Operasjonelle og ikke-funksjonelle krav

> *[Tilgjengelighet, ytelse, nettleserstøtte, datalagring, vedlikehold og drift. Angi målbare kriterier der det er mulig.]*

### 2.5 Sikkerhetskrav (Ife)

> *[Autentisering, autorisasjon per rolle, passordlagring, inputvalidering, sesjoner, persondata og feilhåndtering.]*

#### Autentisering

Brukere registrerer seg og logger inn med e-post og passord via `POST /api/auth/register` og `POST /api/auth/login`. Ved innlogging slår serveren opp brukeren på e-post og sammenligner passordet med den lagrede hashen. Ved feil svarer serveren alltid med samme melding og statuskode (401), uavhengig av om e-posten eller passordet var feil, slik at en angriper ikke kan finne ut hvilke e-poster som er registrert.

#### Passordlagring

Passord lagres ikke i klartekst. Hver bruker får et tilfeldig salt, og passordet hashes med scrypt. Salt og hash lagres sammen i kolonnen `passord`. Ved innlogging brukes det lagrede saltet på nytt, og hashene sammenlignes med `crypto.timingSafeEqual` for å unngå timing-angrep.

#### Sesjoner

Ved vellyket innlogging lager serveren et tilfeldig token (32 byte) som lagres i minnet på serveren og sendes til nettleseren som en cookie med `HttpOnly`. Cookien kan dermed ikke leses av JavaScript på siden. Sesjonene ligger i minnet, så alle blir logget ut nåt serveren restarter. Planlagt forbedring er å lagre dem i en egen databasetabell. For å unngå forveksling med studieøkter kaller vi dette «innloggingsøkter».

#### Inputvalidering

Serveren avviser ugyldig JSON og manglende e-post eller passord (400). Alle databasespørringer bruker parameteriserte spørringer (`?`), som beskytter mot SQL-injeksjon. Validering av e-postformat og passordlenge er ikke gjennomført ennå.

#### Persondata

Vi lagrer e-post, brukernavn (utledet fra e-posten) og passordhash. Databasen har en visning, `registrerte_brukere`, som utelater passordet. Applikasjonen kjører foreløpig over http, så innloggingsdata sendes ukryptert. Ved en reell lansering må må HTTPS brukes, og cookien må få `Secure`-flagget.

#### Feilhåndtering

Serveren svarer med JSON og riktig statuskode:

| Statuskode | Betydning |
|---|---|
| 400 | Ugyldig input |
| 401 | Feil innlogging |
| 409 | E-post som allerede er i bruk |
| 500 | Serverfeil |

En feilaktig forespørsel skal ikke kunne få serveren til å kræsje

### 2.6 Use case narrativ og diagram

#### Use case story 1 (Ife): Andrea joins a study session

*It's Thursday afternoon and Andrea is working on an algmet problem due on Monday. She’s stuck on a problem, but she knows that she will get through it faster with somebody else, but all her friends are busy. She opens Study Buddy.*

*She has already used the app before, so she just needs to login on a simple log in screen. Email and password fields, a log in button and a smaller forgotten password link underneath. She enters her credentials, and the app shows a loading screen while it verifies against the backend and then takes her to a home tab.*

*The home tab shows her planned sessions and right now it’s empty. There is light grey empty state message that says, “No sessions yet” and a + button. At the bottom of the screen, she sees three tabs Home, Sessions and settings. Since she wants to find a session, she hops over to the sessions tab.*

*This tab shows a scrollable list of the active sessions happening right now, each one showing the course code, a short title, and how many spots are filled. At the top there is a filter where she can narrow down the list by subject. She sets the filter to IDATG2102 and the list updates to show only algmet sessions. She sees a session that has 3/6 members and taps on it and sees the names of those in it along with an avatar/profile picture and a request to join button.*

*A request is sent to the host while on Andrea’s screen it shows disables the button and shows “Pending”, the host accepts the request, and Andrea gets a notification/pop up that the request has been approved and which room the session is in. The session now shows in Andrea’s home tab.*

*Another day Andrea wants to host her own study session for a different course, Operativ Systemer, since she couldn’t find one to join. She goes to the home tab and taps the + button. A form appears asking for subject/course from a searchable dropdown menu, location, date and time, max participants and a description which is optional. The session immediately appears on her home tab and everyone else’s sessions tab.*

<img width="1920" height="1080" alt="use case" src="https://github.com/user-attachments/assets/e14c5a6c-05e5-45c5-acd2-30e3d0ebf1f5" />

### 2.7 Domenemodell

<img width="649" height="368" alt="UMLStudyBuddy2026-09-29" src="https://github.com/user-attachments/assets/391b8e0b-61b5-464f-b931-f0f874e47646" />


Domenemodellen beskriver de viktigste entitetene, database attributene og relasjonene mellom dem. Databasedesiget implementerer modellen gjennom et relasjonelt databaseskjema som består av fem SQL tabeller.

UML modellen og det relasjonelle schemaet representerer ulike aspekter av systemet. UML modellen beskriver domenets klasser, attributer og relasjonene mellom klassene. Det relasjonelle skjemaet beskriver hvordan disse elementene implementeres i databasen gjennom kolumner, knokkler, og begrensninger.

Det kan viedere utforske med en ER –digram (Entity-relationship diagram) for a beskrive de ulike entitetine og hvilken relasjoner skal utformes på skjermen.

### 2.8 Prioritering og akseptansekriterier

> *[Marker MVP-krav og beskriv hvordan hvert sentrale krav verifiseres.]*

MVP-en presenteres gjennom to komplementære prototyper. en interaktiv Figma-prototype spesifiserer foreslåtte brukerflyter (UX/UI), og en funksjonell kodeprototype som demonstrerer sikker innlogging og registrering, NodeJS-serverkobling, og en live databasekobling med verifiserte API-endepunkter til et sett SQL-tabeller. Server funksjonalitet var verifisert med bruk av Postman.

---

## 3 Arkitekturskisse

> *Omfang: ca. 2–3 sider. Skill mellom arkitekturforslag og det som er implementert.*

### 3.1 Systemkontekst og klient–tjener

> *[Beskriv nettleserklient, Node.js applikasjon, database og eventuelle eksterne datakilder.]*

Vi bruker serverbasert databehandling for vår NodeJS app, det inkluderer også validering av innsendte data, bruker autentisering, tilgangsrettigheter, og sikker datalagring med encryptert og hashet passord. Nettleseren front-end kan presentere form spesifikasjoner, men NodeJS server kode validerer forespørsler og handhever tilgangsrettigheter. Et eksempel en innlogget bruker kan redigere bare egne sine profil, eller de med ‘kollokvie-vert’ status kan opprette en study-session.

Eventuell utplassering av appen det kreves HTTPS beskyttelse av koblingen mellom nettleser og serveren. I denne arkitekturen systemkonteksten betyr web-appens back-end ansvar (I stedet for Windows SYSTEM tilgang, f.eks...)

### 3.2 UML arkitekturdiagram

> *[Sett inn komponentdiagram og eventuelt deployeringsdiagram som viser moduler, grensesnitt og kjøring på maskinvare.]*

<img width="581" height="355" alt="UML" src="https://github.com/user-attachments/assets/acaef02e-5476-4353-ad5f-55cf8dfc59f6" />

### 3.3 Modulstruktur og ansvar

> *[Frontend, API/ruter, autentisering, grupper, datatilgang. Beskriv høy sammenheng og tydelige avhengigheter.]*

Klient –side front-end tolker og viser DOM elementer gjennom HTML og CSS på skjerm. Nettleseren tolker HTML for a bygge DOM, CSS beskriver stiler og visuell utforming, mens JavaScript kjører for a handtere interaktive atferd og oppdatere DOM.

Oppdattering av DOM blir uttrykt som innhold på front-end som forskjellige roller (admin, vert, bruker, student) har tilgang til. Også DOM blir oppdatert med ny kalander baserte studieøkter i en front-end CRUD (Create, Read, Update, Delete) format. En vert kan utfylle en HTML-form der de CREATE en studie-session som er sendt som en POST med HTTP protokoll til databasen der den er lagret. Når siden er oppfrisket det nås nye studieøkter med en GET metode. På den “Aktive Sessions Side” blir UPDATE vist. En vert kan også oppdatere detaljer, eller fjerne DELETE en Study Buddy kalanderhendelse elle studie økt.

Responsive oppsett med CSS Flexbox tilpasser grensesnittet til ulike skjermstørrelser og starter fra et mobilt utgangspunkt.

#### Grupper

### 3.4 Arkitekturmønstre og domenedesign

> *[Beskriv klient–tjener, frontend og backend, og hvordan domenebegrepene gjenspeiles i modulene.]*

Klient-tjener kjør i brukerens nettleser, ellers (eventuelt) som en installert app. Det inkluderer UI, handtering form input, sending av forespørsler til Node.js serveren, og visning av respons(svar). En progressive web app (PWA) også kan gjør ting effektivt med caching av bilder og lokal lagring av bruker preferanser.

### 3.5 Kjøring og drift

Node.js serveren kjører på serveren, mens klientside HTML, CSS og JavaScript kjører i nettleseren. En SQL-database kjører som en separat tjeneste, koblet til via Node. Js serveren. En stor del av fordelen for **NodeJs** er asyncron prosessing som betyr mindre venting og effektiv nettverkskommunikasjon.

Tilgangskontroll også håndteres på serversiden, derfor sensitive opplysninger ikke eksponeres i nettleseren.

<img width="781" height="516" alt="server" src="https://github.com/user-attachments/assets/ac2dfb78-2230-4140-9768-55a72210507c" />

I utviklingsmiljøet: Node.js og databasen kjører i Github; **codespaces**, cloud-basert utviklingsmiljø. Nettleseren kobler til Node.js via en videresendt port (f.eks. Port:3000 for nettleser og Port:8080 for MyPhpAdmin).

I tilfellet **XAMPP** kjører databasen lokalt på utviklerens PC. NodeJS kjører uavhengig på PC-en.

### 3.6 Tilgangsstyring og observasjon

> *[Beskriv kontroll av brukerroller, logging, feilhåndtering, konfigurasjon og enkel driftsovervåking.]*

**Autentisering** systemet toggler mellom registrering som oppretter nye brukere, mens login verifiserer registrerte brukere når de logger inn. Begge deler bruker security hashing.

Front-end **autorisasjon** skal kunne behandle tilgang til innhold og funksjonalitet inne i appen.
Vi spesifiserer for vert, admin, studenter, og gruppe- deltaker roller eller status.

---

## 4 Utvalgt detaljdesign

> *Omfang: ca. 1–2 sider. Velg én sentral del, for eksempel gruppedannelse.*

En sentral del av denne fasen av prosjektet er vært a etablere en avtalt webutviklings, utviklingsarbeids- og team prosess. Dette er spesielt viktig fordi vi har fulgt ulike progresjoner i studie- og arbeidslivet og har varierte ferdigheter innen programmering og koding. Med dette i bakhodet, har vi gjort en spesiell innsats for a vurdere verktøy og utviklingsarbeidsflyt i Git-prosjektrepositoriet og kodebasen.

Selv om vi har identifisert spesialiseringsomrader for a veilede oppgavedelegering, er hvert teammedlem også interessert i a utvikle bedre ferdigheter innen fullstack-utvikling, inkludert front-end, back-end og server-side programmering. Vare felles læringsmål omfatter også prosjektledelse, interaksjonsdesign, UX/UI og tjenestedesign, med vekt på mobil først design i en web app.

### 4.1 Database og datamodell

> *[Tabeller, nøkler, relasjoner og relevante begrensninger.]*

![[Innhold i studenter-tabellen, hentet via MariaDB i terminalen](https://claude.ai/chat/images/studenter-tabell.png)](images/studenter-tabell.png)
<img width="1203" height="248" alt="Screenshot 2026-10-16 183308" src="https://github.com/user-attachments/assets/45d40908-303f-44f2-a591-c557f939390f" />

<img width="1203" height="248" alt="Screenshot 2026-10-16 183308" src="https://github.com/user-attachments/assets/d53fa845-ebda-43c0-915a-cc5af0404e41" />
<img width="967" height="316" alt="Screenshot 2026-10-14 202908" src="https://github.com/user-attachments/assets/b005269d-ba63-4eb7-ad9e-da1d225436f1" />

<img width="1203" height="248" alt="Screenshot 2026-10-16 183308" src="https://github.com/user-attachments/assets/ac244401-c56a-4020-b34c-386baf0605e3" />

### 4.2 API-struktur

MariaDB brukes som database server i GitHub kodebasen. Den tilbyr god kompatibilitet med SQL syntaksen, protokollene, og Node.js MySQL driverne for arbeidet vart; derfor vi enda behandle prosjektets databaseløsning som MySQL-kompatibel SQL. phpMyAdmin er ikke en annen database; det forklares snarere som en nett-baserte administrative grensesnitt som brukes for visning og til administrere MariaDB/MySQL databasen. Derfor, MariaDB, MySQL-verktøy, og phpMyAdmin fungerer som komponenter i det samme database oppsettet i stedet for tre forskjellige databaser valg.

Databaseløsningen for “Study Buddy” kode-prototypen er distribuerte i hver sine utvikler-stasjonene. Selv om det finnes noen alternativene for hvordan hver utvikler (dev) skal opprette verktøyene på sine egne PC-er, men MySQL og tabell-strukturene blir spesifisert til felles.

<img width="967" height="316" alt="Screenshot 2026-10-14 202908" src="https://github.com/user-attachments/assets/15ffac88-cb07-4dcc-ad13-11fd81bd86e1" />



> *[Metode, endepunkt, tilgangskrav, forespørsel og svar for valgte operasjoner.]*

### 4.3 Brukergrensesnitt og objektorientert design (UI/UX og interaksjonsdesign)

> *[Viktige skjermbilder, flyt, validering og relevante klasser eller moduler.]*

<img width="442" height="156" alt="figma flow" src="https://github.com/user-attachments/assets/d1b80a8e-ba5f-48dd-9d7e-333f430318cd" />


Høy fidelitet, brukertestbar prototype “flows” er forberedt for viedere utvikling av flyt og oppforsel av knapp og varierte front-end funksjoner. Vi bruker Figma for enkel front-end spesifisering av layout i app prototypen, og Code Pen for kodet testing HTML, CSS, JavaScript sketches. Det er en del av design prossessen som ligger ofte før Front-End. Vi starter uansett med noen tekiske og operasjonelle krav, og demonstrere interaksjoner og UI design, typografi, farger, utseeende skjermer og kan begynne a teste logic til burker navigering.

En typisk flytt i det front-end design prossessen utvikles gjennom:

1. Definisering av operasjonell krav samt med en god idee om hvem brukere er (brukerhitorier eller scenarioer).
2. Wireframes, use-case diagramer
3. UI design og protyping (Figma flows).
4. Bruker testing, og eventuellt
5. Utvikling i kode: Imlementert i HTML, CSS, JS, og backend kode.

Arkitekturen var er delt mellom front-end, backend og server side processing. (Vanligvis kan vi katagorisere server-side process som back-end, men vi ser dem for tiden i system skjema kontekst.) Front-end handterer brukergrensesnitt i nettleseren, mens server-side prossessing pa serveren handterer kommunikasjon med databasen.

Vi planlegger eventuell brukertesting i siste del av oktober.

---

## 5 MVP og demonstrasjonskjøring

> *[Angi hvilke funksjoner som faktisk kan kjøres ende til ende. Beskriv testbrukere/roller, nødvendige oppstartsdata og stegene: registrering eller innlogging → opprette gruppe → vise gruppe → endre gruppe → slette gruppe. Oppgi kjente begrensninger.]*

- Registrer en ny bruker og logg in med en hashet passord som lagres pa SQL databasen.
- Som autentisert vert bruker kan utfylle en studie okt kollokviegruppe som vises i en front-end CRUD som en ‘studie session’ card, eller kallander oppsumering. (koden er

---

## Vedlegg og referanser

- **Figma-flow:** <https://www.figma.com/proto/z56jzqN8cyImzh97Dt1g7R/Study-Buddy?node-id=2-1443&starting-point-node-id=2%3A1443&t=hLZKoLB60qvTSo0o-1>
- Hahn, E. M. (2016). *Express in action: Writing, building, and testing Node.js applications.* Manning Publications.

https://studntnu-my.sharepoint.com/:w:/g/personal/artjo_ntnu_no/IQAdz3D4QGkmQ5pjG_0SWarwAUWYxaQ3O-blzsFzB5kijM0?e=aeyfcw