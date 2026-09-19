# 1 Mål

### 1.1 Bakgrunn

Studentlivet er ofte preget av mange lange timer der man sitter alene og jobber med skole, og det kan være vanskelig å finne folk som jobber med samme emne eller som har lignende akademiske mål. I tillegg kan det, spesielt som ny student, være vanskelig å bli kjent med nye folk — særlig for dem som ikke er så sosiale eller deltar mye på arrangementer. I noen tilfeller fører dette til mye isolert selvstudium, redusert motivasjon og færre muligheter for sosialisering.

Å studere sammen med andre har vist seg å øke forståelse og motivasjon, men per nå har vi ikke mange ressurser her på NTNU som gjør det enkelt å finne folk man kan studere med som man ikke allerede er venner med. Dette motiverte oss til å lage Live Study Buddy, en mobilapplikasjon som hjelper NTNU-studenter med å enkelt finne andre som jobber med samme emne på campus, og koble seg sammen med dem som studiepartnere.

Prosjektet er en praktisk integrasjonsoppgave som integrerer frontend, backend og database, noe som gjenspeiler vanlig praksis for programvareutvikling i arbeidslivet. Ved å bygge Live Study Buddy håper vi å hjelpe NTNU-studenter til å studere bedre og sosialisere seg mer, samtidig som vi får praktisk erfaring med full-stack-utvikling og gruppearbeid.

### 1.2 Produktvisjon

I motsetning til dagens situasjon der de fleste finner ikke noen å studere med utenfor sin vennekrets, vil Live Study Buddy gjøre det mulig å opprette og finne live studieøkter for et gitt fag med angitt tid, sted og antall plasser, slik at studenter kan sende forespørsel for å bli med i en økt som passer dem.

### 1.3 Prosjektmål 

### 1.3.1 Effektmål

Hjelpe studenter ved NTNU i Gjøvik etablere nye studierelasjoner på tvers av eksisterende vennekretser
#### 1.3.2 Resultatmål
Et fungerende demo app (MVP) der studenter kan opprette og bli med på live studieøkter med en begrenset mengde fag innen 9. Desember som demonstrerer prosjektets viktigste funksjoner. Utvikling av en "mobile-first" web application (PWA) funksjonell prototype.
 
Prosjektet implementerer enkel CRUD-operasjoner, samt dynamisk gruppering og oppdatering av online brukere i studiekollokvier: 
dvs. Innlogging/brukerhåndtering, opprett/oppdater data (CRUD), fyll ut/skjønn deg i en gruppe, vis den resulterende informasjonen. 
Det benyttes vanlige programvare HTML, CSS, JavaScript, (plus ubestemt backend struktur). GitHub for versjonskontroll og samarbeid.

#### 1.3.3 Læringsmål  (Hva skal vi lære ved å gjøre det?)
Gruppen ønsker å bli bedre til å anvende teoretisk kunnskap fra studiet i et praktisk prosjekt, samt utvikle bedre samarbeidsevner ved å fordele oppgaver basert på hverandres styrker og erfaring. 

# 2 Prosjektomfang

Web Development, frontend- og backend- utvikling, brukergrensesnitt og interaksjonsdesign, databehandling.

### 2.1 Fagområde

Prosjektet ligger innenfor fagområdene programvareutvikling, webteknologi og databaser. Det innebærer utviklingen av en nettbasert app 
hvor brukere kan finne og bli med i uformelle studiegrupper og fagbaserte aktiviteter i bygningene. Konseptet er for en app som legger til rette for bredere sosial kontakt for andre studenter i alle studiene som tilbys på campus. Appen skal støtte selvorganiserte kollokviegrupper og fungere som et sosialt oppmøte- og koordineringsverktøy innenfor det registrerte studentmiljøet. Den retter seg mot studenter som ønsker å møtes for faglig arbeid i en uformell sosial kontekst.

### 2.2 Avgrensning

Appen vil fungere som en prototype med eksempeldata om ekte kurs og pensum temaer. I denne forstand er den demonstrerbar, men ennå ikke koblet til alle datatillatelser og beskyttede studentdata som StudentWeb eller Canvass. Datamodellen beskriver de sentrale entitetene og relasjonene i prototypen. Modellen inkluderer også en konseptuell klasse digramering (UML) av hvordan systemets bruker- og innloggingsdata kan knyttes til en sikker identitets- eller studenttjeneste (som FEIDE).

### 2.3 Oppgavebeskrivelse

#### 2.3.1 funkjonelle krav

 - Systemet er utbygde pa teoretiske "mobil-first" app prinsipper.
 - Brukere skal kunne registere seg og logg in med en utvalgte avatar.
 - Systemet tildeler en brukerrolle og autentiserer synlig innhold og funksjoner (f.eks. administrator, spill, innhold)
 - Brukere skal kunne utfylle skjeamer som beskriver titel, emne, 
 - Systemet kobles til database
 - Brukere skal kunne søke etter nåværende studiekamerater i de tilbudte kurstilbudene.
 - Vi bygger den opp om ekte aktive emner som pågår i bygget utover uka, feks.
 - Noen enkle aktiviteter, spill eller animasjoner, relatert til kontekst med lenker til «venner / kollokviegrupper»

#### 2.3. Operasjonelle krav

 - Operasjonelle krav beskriver krav til distribusjon, pålitelighet, kompatibilitet, ytelse og vedlikehold:
   Vi tenker foreløpig av en "mobile-first" app som har kombatibilitet være tilgjengelig på både mobile enheter og datamaskiner. 

# 3 Prosjektorganisering

### 3.1 Roller

* Researcher
* Back-end - Ife
* Front-end - Art
* Scrum-master/Fremdriftsansvarlig - Beab
* Database administrator - Beab 
* Rapportansvarlig - Ife

**Merknad:** Ingen roller er fastsatte og ansvarsområdene vil rulleres etter behov

### 3.2 Rutiner og Grupperegler 

**Møter og tilstedeværelse**
* Møter hver torsdag fra klokka 11:15 til 14:00. Ved eventuelle behov, så diskuteres enda et møte mellom gruppemedlemmer hvor dag, klokkeslett og fysisk eller digital møteplass avtales på forhånd.
* Oppmøte til disse møtene er obligatoriske. Fravær fra disse møtene må bli varslet om.
* Ved eventuelt fravær, så må det bli varslet om på forhånd i god tid før avtalt møte og med begrunnelse. Fravær relatert til sykdom varsles senest 24 timer før møtet, mens andre former for fravær, som reise, jobb, eksamener og liknende henvendelser, varsles dette senest 3 dager før avtalt møte. 
* Ved gjentakende fravær fra møtene tas dette opp i gruppen og direkte med det aktuelle gruppemedlemmet. Hvis dette gjentar seg, selv etter konfrontering, så kontaktes emneansvarlig.

**Kommunikasjon**
* Gruppen benytter Microsoft Teams som hovedplattform for kommunikasjon og koordinering utenfor avtalte møter. 
* Forventet responstid fra hvert gruppemedlem er maksimalt 12 timer i hverdager og mellom 24 og 48 timer i helger.

**Arbeidsfordeling og ansvar**
* Fordeling av arbeid gjennomføres i gruppens Scrum-møter. Oppgavefordelingen vurderes og bestemmes i felleskap.
* Det er ikke fastsatt permanente roller og ansvarsområder i gruppen. Ansvar og roller fordeles under Scrum-møtene, basert på prosjektets behov og fremdrift.
* Dersom et gruppemedlems arbeid ikke oppfyller de avtalte kravene, skal dette tas opp i gruppen. Gruppemedlemmet skal få nødvendig støtte og veiledning fra de andre medlemmene for å kunne forbedre og tilpasse arbeidet til forventet nivå.

**Håndtering av Konflikter**
* Hvis det oppstår en konflikt eller uenighet mellom gruppemedlemmene, så løses dette med en gruppeavstemning. 
* Dersom en konflikt ikke løses gjennom avstemning i gruppen, skal saken tas opp videre med emneansvarlig ved neste veiledningsmøte. 

**Retningslinjer for bruk av KI**
* Bruk av Kunstig intelligens (KI) er tillatt som et støtteverktøy i prosjektarbeidet. Det forventes at gruppemedlemmene selv forstår og kan forklare innholdet. All bruk av KI skal dokumenteres på en tydelig måte, slik at det spesifiseres hva verktøyet blir brukt til og hvilken sammenheng det er benyttet.

# 4 Hovedinndeling i prosjektet

### 4.1 Oppsett av Scrum i prosjektet

#### GitHub Projects selv tilbyr et Scrum board. GitHub Roadmap view er det nærmeste et Gantt diagram.

### 4.2 Milepæler
#### M1 – Project scope defined (1st utkast 7.9.26) Requirements, delimitations, roles, and basic concept agreed

# 5. Risikostyring

### 5.1 Risikoidentifisering
**Datainnbrudd:** Uautoriserte kan finne en måte å misbruke eller omgå sikkerhetssystemene på plattformen. Dette kan føre til tilgang til sensitive data og brukeropplysninger og tilgang til deler av systemet.

**Falske profiler:** Personer kan opprette profiler med falsk identitet eller feil brukerinformasjon ved f.eks. å bruke scripts eller bots som gjør dette for dem, noe som kan føre til svindel av andre brukere, uønsket kontakt og redusert tillitt til plattformen. 

**Nedetid og serverfeil:** Tekniske feil som fører til at plattformen ikke er aktiv. Dette kan komme fra for høy belastning, databasefeil, problemer hos serverleverandør, feil etter en oppdatering, osv. 

**Misbruk av plattformen:** Brukere kan benytte plattformen til andre formål enn det den er laget for. Dette kan være trakassering, spam, prøve å svindle andre brukere, eller akademisk juks.

**Skaleringsproblemer:** Antallet brukere øker på kort tid til det punket der hvor det fører til treghet, feil med plattformen, eller redusert tilgjengelighet.

**Uønsket deling av personopplysninger:** Brukere setter inn personopplysninger som de ikke ønsker å dele til enten produkteiere eller til andre brukere. Dette kan føre til misbruk av personopplysninger og senere redusert tillitt.

**Tap av brukerdata:** Feil i program som skyldes av menneskelig/tekniske feil eller mangelfulle sikkerhetskopieringer, kan føre til tap av brukerprofiler og annen relevant lagret data går tapt. 


### 5.2 Risikoanalyse

Nummer | Risiko | Sannsynlighet | Konsekvens | Tiltak
-- | -- | -- | -- | --
1 | Datainnbrudd | Usannsynlig | Høy | Ja
2 | Falske profiler | Usannsynlig | Middels/Høy | Ja
3 | Nedetid og serverfeil | Sannsynlig | Middels/Høy | Ja
4 | Misbruk av plattformen | Sannsynlig | Lav/Middels | Ja
5 | Skaleringsproblemer | Usannsynlig | Høy | Ja
6 | Uønsket deling av   personopplysninger | Sannsynlig | Høy | Ja
7 | Tap av brukerdata | Usannsynlig | Høy | Ja


### 5.3 Planlegging og Tiltak

Nummer | Risiko | Tiltak
-- | -- | --
1 | Datainnbrudd | Sikre   passordrutiner, bruke kryptering, begrense tilgang til brukerdata og ha jevnlige sikkerhetstester
2 | Falske profiler | Innføre form for 2-trinns verifisering gjennom e-post, mobilnummer, eller innføre bruk av feide innlogging
3 | Nedetid og serverfeil | Bruke stabil hosting, overvåke systemet ofte og ha rutiner ved feil for rask gjenoppretting
4 | Misbruk av plattformen | Ha tydelige bruksvilkår, eventuelt implementere rapporteringsfunksjon, samt mulighet for å suspendere/utestenge brukere
5 | Skaleringsproblemer |  Velge en teknisk løsning som kan håndtere økt trafikk og gjennomføre belastningstester før store lanseringer
6 | Uønsket deling av personopplysninger | Begrense både bruk og synlighet av personlige opplysninger, gi brukeren innstillinger for å kontrollere personvernsinnstillinger og tydelig informere brukeren om hvordan data brukes
7 | Tap av brukerdata | Ta regelmessige   sikkerhetskopieringer og ha rutiner for gjenoppretting av tapt data


# 6. Kvalitetssikring

### 6.1 Plan for dokumentasjon

* Gruppen fører referat fra alle møter i notater i teams chatten
* Tekniske beslutninger som valg av database i prosjektets README på Github
* Sprintmål og fremdrift dokumenteres i Github Prosjektet

### 6.2 Rutiner knyttet til konfigurasjonsstyring

* Kildekode versjonskontrolleres med Git og lagres på Github
* Gruppen jobber i egen feature branches og oppretter pull-request før koden merges til main
* Minst en annen gruppe deltaker skal se over koden før merge


### 6.3 Verktøybruk

* Github for versjonskontroll
* Teams for daglig kommunikasjon
* Github Projects for oppgavestyring og sprintplanlegging

### 6.4 Teststrategi

* Funksjonalitet testes manuelt av gruppemedlemmer før oppgaven merkeres som ferdig
* For kritiske funksjoner skrives enkle automiserte tester der det er hensiktsmessig
* Feil som oppdages blir logget som egne saker i Projects og prioriteres i neste sprint

# 7. Gjennomføring

### 7.1 Gantt-diagram

### 7.2 Første utkast til Product Backlog

# 8. Foreløpig skisse over utviklingsmiljø og aktuell teknologi

* Code editor - VS Code
* Version Control - GitHub
* Project Management - GitHub Projects
* Communications - Teams
* Design - Figma

* Backend - Node.js / Express
* Frontend - No Framework approach, HTML/CSS/JS
* Database - Not decided yet

# 9. Bibliografi

Hahn, E. M. (2016). Express in action: Writing, building, and testing Node.js applications. Manning Publications.

