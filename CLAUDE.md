# CLAUDE.md – Læringsportalen

Dette repoet er **Læringsportalen**: interaktive læringsverktøy for elevene til Eirik (lærer i Osloskolen, ungdomsskole). Elevene velger først **fag**, så **tema**. Alt skal være på **norsk (bokmål)**.

---

## 1. Absolutte regler (bryt aldri disse)

1. **Elevene logger aldri inn.** Alt i portalen må fungere uten konto – ingen claude.ai-lenker, ingen innlogging, ingen API-nøkler.
2. **Lenker som deles med elevene kan ikke inneholde «github».** En github.io-lenke fungerte ikke for klassen. Bruk adressen i punkt 4.
3. **Lærermateriell skal ALDRI ligge i dette repoet.** Repoet er offentlig. Ingen fasit til lærerspill, ingen elevnavn, ingen elevpoeng, ingen PIN-koder, ingen lenker til lærerressurser fra elevsidene.
   - **Unntak bestemt av Eirik 24.11.2026:** standardsett til konkurransemalen (`verktoy/sett/*.json`) kan ligge her med fasit, selv om elevene da kan finne svarene. **Bilder fra opphavsrettsbeskyttede bøker skal likevel aldri ligge her** – de hører hjemme i private lærerspill på claude.ai.
4. **Fakta må være korrekte.** Sjekk fagstoff og fasit nøye. Hvis noe er usikkert: lat være å påstå det, eller marker det.
5. **Lenker elevene får må virke med en gang.** Test navigasjon (forside → fag → tema → tilbake) før du pusher.
6. Eirik liker å **bygge i små steg og sjekke underveis** før man går videre.
7. Vis aldri elevene noe om **fagsamtalen** i KRLE – den skal de ikke informeres om i portalen.

## 2. Publisering og adresse

- Hver push til `main` publiseres.
- **Elevadresse nå:** https://raw.githack.com/krusegull/forste-verdenskrig/main/index.html (githack serverer repoet uten «github» i adressen; kan bruke noen minutter på å vise ny versjon).
- github.io-adressen finnes også, men skal ikke deles med elever.
- **Planlagt:** koble repoet til Vercel med kort navn, forslag `laeringsportalen.vercel.app` (ingen innstillinger trengs – rene statiske filer). Når det er gjort: oppdater adressen her.
- Mulig senere: gi repoet nytt navn (f.eks. `laeringsportalen`) – oppdater da adressen over.
- Githack bruker rå filer: **lenk alltid eksplisitt til `.../index.html`**, ikke til en mappe (`krle/hinduismen/` virker ikke, `krle/hinduismen/index.html` virker).

## 3. Struktur

```
index.html            Forside: velg fag (genereres fra katalog.js)
fag.html?fag=<id>     Temaene i et fag (genereres fra katalog.js)
katalog.js            ALLE fag og temaer – rediger her
portal.css            Felles stil for forside og fagside
README.md             Kort brukerveiledning
samfunnsfag/forste-verdenskrig/   Første verdenskrig (kart + spill)
krle/hinduismen/                  Hinduismen (Reisen + Begrepsreisen)
samfunnsfag/kalde-krigen/         Den kalde krigen (Reisen + Konkurranse JERNTEPPET)
samfunnsfag/nyheter/               Nyheter i verden (kort til Konkurranse NYHETSKAMPEN)
norsk/sinna-mann/                 Virkemidler i bildebok – Sinna Mann (kort til Konkurranse)
norsk/aust-vagoy/                 Dikttolkning – «Aust-Vågøy» (kort til Konkurranse TROSS)
tverrfaglig/8-klassing/            «Er du smartere enn en 8.-klassing?» (tverrfaglig konkurranse, se 6)
verktoy/konkurranse.html          Felles konkurransemal for ALLE fag/temaer (se 6)
arsakskjeden.html, begrepsjakten.html, krigsarkivet.html,
krigsdagbokene.html, togreisen.html   (i rot) = videresendinger til ny plassering – IKKE slett, gamle elevlenker bruker dem
```

### Legge til fag/tema
- **Nytt tema:** lag mappe `<fag>/<tema>/` med `index.html`, legg en linje i fagets `temaer` i `katalog.js` (`navn`, `ikon`, `beskrivelse`, `lenke` til `.../index.html`). `skjult: true` skjuler et tema.
- **Nytt fag:** kopier en fag-blokk i `katalog.js` (`id` = små bokstaver/bindestrek, `navn`, `ikon`, `farge`, `beskrivelse`, `temaer`).
- Hver temaside skal ha en **tilbake-knapp** til `../../fag.html?fag=<id>`.
- Hver tema-mappe skal ha sin egen `index.html` som startside.

### Tekniske prinsipper
- Hver side er **én selvstendig HTML-fil** (CSS og JS inne i filen). Eneste eksterne avhengigheter: Google Fonts (og d3 i WWI-kartet). Sidene må fungere selv om fontene ikke lastes.
- Fremdrift lagres i elevens nettleser med `localStorage` (alltid i `try/catch`). Brukte nøkler: `fvk-progress` (WWI, index.html), `fvkbgr_*` (WWI Begrepsreisen), `hindu_*` (Reisen), `bgr_*` (KRLE Begrepsreisen), `konk_sett_<id>`, `konk_spill_<id>` og `konk_resultater` (konkurransemalen; `konk_lr` i sessionStorage), `kaldkrig_*` (Den kalde krigen – Reisen), `fvkreise_*` (Første verdenskrig – Reisen). Ikke endre nøklene – da mister elevene fremdriften. Siden alle sider deler samme nettsted-opprinnelse, deler de også localStorage – pass på at nye nøkler ikke kolliderer med disse.
- Må fungere på Chromebook/PC (storskjerm) og mobil.

## 4. Samfunnsfag – Første verdenskrig (`samfunnsfag/forste-verdenskrig/`)

For 9. trinn, elevene jobber helt selvstendig. Filer: `index.html` (interaktivt kart år for år 1914–1919 med oppdrag, Norges nøytralitet, lærerboka/quiz – lærerboka-delen har også en læringssti om den russiske revolusjonen), `krigsarkivet.html` (escape room «Krigsarkivet 1914»), `arsakskjeden.html` («Årsakskjeden»), `begrepsjakten.html` (20 begreper, tidsbasert quiz), `begrepsreisen.html` («Begrepsreisen»: samme 20 begreper i 6 «verdener», tre moduser Utforsk/Øv/Test deg – prezi-mønster hentet fra krle/hinduismen/begrepsreisen.html), `krigsdagbokene.html` («Krigens gang»), `togreisen.html`, `reisen.html` («Første verdenskrig – en reise i 14 stasjoner»: samme zoommotor og samme enkle, saklige språk som samfunnsfag/kalde-krigen/reisen.html – Eirik foretrekker denne stilen framfor den metaforiske presentasjonen; stasjoner `hva-er`, `arsaker`, `sarajevo`, `allianser`, `fronter`, `teknologi`, `verden`, `kvinner`, `norge`, `freden`, `russland`, `fascisme`, `kilder`, `quiz`; bygger på Arena 9 kap. 5 og læringsmålene der; localStorage-prefiks `fvkreise_`; første lenke under «Spill» på kartsiden), `presentasjon.html` (Prezi-lignende zoompresentasjon for storskjerm: oversikt → 8 klynger etter læringsmålene i Arena 9 kap. 5 → kort med trinnvis visning (klasse `b`) → «Test deg selv» med snubegreper; piltaster/mellomrom/Esc/F, `#<steg>` i adressen, listevisning på mobil). Lenke til konkurransen **SKYTTERGRAVEN** (`verktoy/sett/samfunnsfag-forste-verdenskrig.json`, 61 begrepsspørsmål i 7 kategorier, alle 500-spørsmål og lynnivå 5 har fem alternativer) ligger også på kartsiden. Eirik ønsker at nye WWI-spill integreres i denne siden, ikke som løsrevne sider. Lenkene mellom filene er relative (`index.html`) – behold dem.

### 4.1 Læreplan: samfunnsfag (LK20, SAF01-05)

Kilde: udir.no, hentet 20.11.2026. Kompetansemål etter 10. trinn (KM-koder) som er relevante for dette temaet – resten av de 19 målene (personlig økonomi, digitale spor, fornorskning av samene, bærekraft osv.) hører til andre temaer i faget og er ikke forventet dekket her:

- **(KM14699)** «gjøre rede for årsaker til og konsekvenser av sentrale historiske og nåtidige konflikter og reflektere over om endringer av noen forutsetninger kunne ha hindret konfliktene» – kjernemålet for hele temaet. Godt dekket: Hendelser, Årsaker/Årsakskjeden, og særlig «Hva hadde du gjort?» (reflekterer direkte over om andre valg kunne hindret/endret utfallet).
- **(KM14705)** «gjøre rede for årsaker til og konsekvenser av terrorhandlinger og folkemord, som holocaust, og reflektere over hvordan ekstreme holdninger og ekstreme handlinger kan forebygges» – delvis dekket (det armenske folkemordet er med som hendelse), men ingen oppgave får elevene til å reflektere over *forebygging* av ekstreme holdninger.
- **(KM14703)** «utforske og beskrive hvordan menneske- og urfolksrettigheter og andre internasjonale avtaler og samarbeid har betydning for nasjonal politikk, menneskers liv og likestilling og likeverd» – Folkeforbundet er nevnt (index.html, begrepsjakten.html), men ikke utdypet som egen oppgave.
- **(KM14700)** «drøfte hvordan framstillinger av fortiden, hendelser og grupper har påvirket og påvirker folks holdninger og handlinger» – delvis dekket via krigsskyldparagrafen/Versailles («Hevn eller forsoning?»), men ingen egen propaganda-/framstillingsoppgave.
- **(KM14701)** «vurdere på hvilke måter ulike kilder gir informasjon om et samfunnsfaglig tema, og reflektere over hvordan algoritmer, ensrettede kilder eller mangel på kilder kan prege forståelsen vår» – **ikke dekket**. Kildene står listet i footeren på index.html, men ingen oppgave får elevene til å vurdere eller sammenligne dem kildekritisk.
- **(KM14702)** «utforske hvordan teknologi har vært og fremdeles er en endringsfaktor, og drøfte innvirkningen teknologien har hatt og har på enkeltmennesker, samfunn og natur» – godt dekket (giftgass, stridsvogner, ubåter, maskingevær er med i flere spill).
- **(KM14704)** «sammenligne hvordan politiske, geografiske og historiske forhold påvirker levekår, bosettingsmønstre og demografi i forskjellige deler av verden i dag» – delvis dekket via «Et nytt kart over Europa», men kobler ikke eksplisitt til situasjonen i verden *i dag*.

Kjerneelement mest relevant: **Samfunnskritisk tenking og samanhengar** (brot/kontinuitet, historisk empati, makt og maktrelasjoner – appens kjerne) og **Demokratiforståing og deltaking** (hvorfor konflikter oppstår og håndteres – «Hva hadde du gjort?» treffer dette presist).

Tverrfaglig tema **Demokrati og medborgerskap** nevner eksplisitt forebygging av ekstreme holdninger/handlinger og terrorisme. Relevant bakgrunn for fascisme/kommunisme-innholdet (22. juli-pensum selv hører ikke hjemme i en WWI-app og skal ikke tas inn her).

**Avvik å være obs på (varsel til Eirik):**
1. Ingen kildekritikk-oppgave (KM14701), selv om kilder listes i footeren.
2. «Militarisme» (våpenkappløp/opprustning) er ikke nevnt som eget begrep noe sted, selv om det tradisjonelt står sammen med nasjonalisme og imperialisme i årsaksforklaringer til krigen. Alliansesystemet dekkes implisitt gjennom hendelsene, men ordet «militarisme» finnes ikke i appen.
3. Folkeforbundet/internasjonale avtaler (KM14703) er nevnt, men har ingen egen oppgave eller stasjon.

Endrer noe av dette seg (nye kompetansemål-koder, ny versjon av læreplanen), oppdater denne seksjonen – ikke stol på hukommelse, sjekk udir.no på nytt.

## 5. KRLE – Hinduismen (`krle/hinduismen/`)

### Bakgrunn
- 9. trinn, **8 uker, én time (ca. 60 min) i uka**, startet november 2026.
- Trinnet har et felles PowerPoint-opplegg (de andre klassene følger det). Eiriks klasse gjør **sitt eget opplegg** rundt disse sidene, men elevene **må kunne alt som står i trinnets PowerPoint** (se 5.4).
- Læreplan: KRLE (LK20), ny versjon **RLE01-04 gjelder fra 1. august 2026** – kompetansemål etter 10. trinn, hinduismen dekkes av «andre religions- og livssynstradisjoner» (mål 1, 2, 6, 7, 8, 9, 10 m.fl.).

### 5.1 Filer
- `index.html` – startside for temaet (to kort: Reisen, Begrepsreisen) + tilbake-knapp til KRLE.
- `reisen.html` – «Hinduismen – en reise i 13 stasjoner»: Prezi-lignende zoomkart, stasjoner med fagtekst, oppgaver (sant/usant, koble, rekkefølge, snukort, refleksjon), begrepsbank, læringsmål. Direktelenke til stasjon: `reisen.html#<id>`.
- `begrepsreisen.html` – «Begrepsreisen»: 39 begreper i 6 «verdener», tre moduser: Utforsk (zoom), Øv (snukort), Test deg (begrepsmatch på tid).

### 5.2 Stasjoner i Reisen (id → tittel)
`hva-er` Hva er hinduismen? · `historie` Historien · `guder` Gud og gudene (inkl. familietre: Shiva+Parvati → Ganesha, Murugan; Vishnu+Lakshmi → avatarene Rama, Krishna) · `symboler` Gudenes symboler (Vishnu og Shiva) · `samsara` Livets kretsløp (atman, samsara, karma, moksha, dharma, tre veier til frelse, fire livsmål, «verden er evig»/syklisk tid, yugaer) · `skrifter` Hellige skrifter · `praksis` Tro i praksis (puja/pudsja, murti, darshan, prasad, templet: ved vann, firkantet, tårn = fjell, innerste rom = hule, prestene, livsriter) · `hoytider` Høytider (Diwali/divali, Holi, Navaratri, Ganesh Chaturthi, Thai Pongal) · `etikk` Leveregler og kaste (leveregler, fire livsfaser, varna, jati, dalit, ahimsa, Gandhi) · `kjonn` Kjønn og samliv · `mangfold` Mangfold og retninger (vaishnavisme, shaivisme – sterkest i Sør-India/blant tamiler, shaktisme; Hare Krishna, yoga, hindunasjonalisme framstilt nøytralt) · `norge` Norge, medier og kilder · `quiz` Sluttquiz (15 spørsmål).

**Fordypning (ikke i trinnets PowerPoint):** `skrifter` (delvis), `kjonn`, Gandhi-delen av `etikk`, hindunasjonalisme, kildekritikk/populærkultur i `norge`.

Begrepene bruker samme navn som læreboka Horisonter 9 / trinnets PowerPoint: «handlingens vei», «erkjennelsens vei», «kjærlighetens vei»; «pudsja» og «divali» står i parentes.

### 5.3 Begrepene i Begrepsreisen (6 verdener)
- **Sjelen og kretsløpet:** Atman, Brahman, Samsara, Gjenfødelse, Karma, Moksha
- **Plikt og leveregler:** Dharma, Ahimsa, Satya, Livsfasene, Varna, Kaste (jati), Dalit
- **Guder og avatarer:** Trimurti, Brahma, Vishnu, Shiva, Avatar, Shakti, Ganesha
- **Tilbedelse og tempel:** Puja, Murti, Darshan, Prasad, Mandir, Mantra, Om
- **Veier og tid:** Handlingens vei, Erkjennelsens vei, Kjærlighetens vei, Syklisk tid, Yuga, Kali yuga
- **Høytider og ritualer:** Diwali, Holi, Navaratri, Samskara, Kremasjon, Pilegrimsreise

Viktige formuleringer som skal holdes konsistente: karma er en lov om årsak og virkning, **ikke** en straff fra en gud · Brahman (alt) ≠ Brahma (skaperguden) · «polyteisme» passer dårlig fordi mange ser gudene som sider ved Brahman · ca. 1,2 milliarder hinduer, verdens tredje største religion, ca. 8 av 10 i India · kastediskriminering forbudt i Indias grunnlov fra 1950 (Ambedkar).

### 5.4 Dette MÅ elevene kunne (fra trinnets PowerPoint)
Sentrale trekk · viktige historiske hendelser · hinduismen i og utenfor India · viktige guder og guddommer · helligdager · kastesystemet · viktige begreper (dharma, samsara, karma, moksha, atman, Brahman) · puja · tre veier til frelse · overgangsritualer · «verden er evig» (syklisk syn) · leveregler · hindutempelet (hva man ser og hører, arkitektur, prestene) · gudenes symboler og familietre.
Trinnets PowerPoint inneholder elevlister – **legg aldri elevnavn i repoet.**

### 5.5 Åttukersplan (ligger som dokument på claude.ai, ikke i repoet)
1. Hva er hinduismen? (stasjon 1–2, tidslinje) · 2. Livets kretsløp og verden er evig (5) · 3. Gud og gudene (3, ekspertpar Ganesha/Krishna/Rama) · 4. Symboler og tre veier (4, 5) · 5. Puja og hindutempelet (7, tegn et tempel) · 6. Høytider og overgangsritualer (8, 7) · 7. Leveregler, kaste og hinduismen i Norge (9, 11, 12) · 8. Repetisjon og vurdering (13 + lærerspill).
Status 20.11.2026: klassen hadde nesten fullført gallery walk-starteren (trinnets slide ~8); neste time = resten av uke 1.

## 6. Konkurransemalen (`verktoy/konkurranse.html`) og Norsk

### Konkurransemalen
- Én felles, **tom** spillmotor (samme format som lærerspillene YUGA/FRONTLINJEN/SI FRA): skjebnehjul (velg selv, tilfeldig lag, lynrunde, dobbel ✖️2, samarbeid, bonus), opptil **8** kategorier × 5 nivåer (100–500), lynspørsmål på nivå 1–5, fire faser som blir vanskeligere, kraftkort (tilfeldige, maks 3), angrep på 500 i finalen, elevnavn, lærer-PIN og lærervisning. Poengstripe/toppliste/knapper ligger i en smal kolonne til HØYRE for hjul/tavle (ikke en stripe over - gir hjulet mer plass), med 1./2./3.-rangering alltid synlig og en egen «🏆 Toppliste» for å se stillingen når som helst.
- **Jokeren:** hvert lag får i tillegg én GARANTERT joker (fjerner to gale svar) som varer hele spillet, uavhengig av de tilfeldige kraftkortene - knappen ligger på spørsmålskortet til laget har brukt den.
- **Leseoppgaver:** et spørsmål kan ha en valgfri lesetekst (nyhetssak, forskningsartikkel e.l.). Laget må lese teksten i et fast antall sekunder (30 som standard, justerbart 10–90 i «✏️ Rediger spørsmål») FØR svaralternativene vises. I motsetning til bilde-huskeoppgaven (som skjules igjen, se under) blir lesteksten liggende synlig som referanse mens laget svarer, siden dette skal teste leseforståelse, ikke hukommelse. Brukes foreløpig i NYHETSKAMPEN («Leseforståelse») og i `tverrfaglig-8-klassing` («Leseforståelse»).
- **Ingen spørsmål eller fasit ligger i repoet.** Læreren lager kategorier, spørsmål, 2–6 svaralternativer, riktig svar, forklaring og bilder i «✏️ Rediger spørsmål». Alt lagres i lærerens nettleser (`konk_sett_<id>`); spilltilstand og elevnavn i `konk_spill_<id>`. «📤 Lagre som fil» / «📥 Hent inn sett» flytter et sett mellom PC-er (JSON med bildene innebygd).
- Bilder kan vises sammen med spørsmålet, i X sekunder før spørsmålet (huskeoppgave) eller etter svaret.
- **Samarbeid:** laget velger et hjelperlag og et spørsmål; riktig svar = 250 poeng, og 250 til hjelperlaget hvis læreren bekrefter at hjelpen bidro. Feil svar koster ingenting.
- **Finnes automatisk i alle fag:** `fag.html` legger til et 🏆 Konkurranse-kort sist i hvert fag (`?sett=<fag>&fag=<fag>&tilbake=../fag.html?fag=<fag>`). Nye fag i `katalog.js` får kortet uten mer arbeid.
- **Flere sett per fag:** på startskjermen velger læreren spørsmålssett i en meny eller lager et nytt («＋ Nytt sett» → id `<fag>-<navn>`). Menyen viser alle sett i nettleseren som hører til faget (`<fag>` og `<fag>-*`), også sett som åpnes fra en temaside.
- **Lenke fra en temaside (valgfritt):** `../../verktoy/konkurranse.html?sett=<fag>-<tema>&tilbake=../<fag>/<tema>/index.html` – brukes av Sinna Mann.
- **Standardsett:** `verktoy/sett/<sett-id>.json` (samme format som «Lagre som fil») lastes automatisk hvis læreren ikke har en egen versjon i nettleseren. `verktoy/sett/liste.json` lister standardsettene (`id`, `tittel`) så de vises i menyen i riktig fag. Har læreren endret et standardsett, brukes den lokale versjonen; «↺ Tilbake til standardsettet» i redigeringen henter standarden igjen.
- **Kobling til Lærerrommet (laererrommet.vercel.app, Eiriks innloggede lærerapp – privat repo krusegull/laererrommet):**
  - *Inn (fra Lærerrommet):* Klassekart → Poeng → «Start konkurranse med gruppene» åpner `konkurranse.html?sett=<fag>&fag=<fag>#lr=<json>` med lag og elever fra klassekartet. #-delen sendes aldri til serveren; den lagres i `sessionStorage` (`konk_lr`, bare fanen) og fjernes fra adressen. Banner «Lagene er hentet fra Lærerrommet» + «Ikke bruk disse lagene». Elev-id-ene huskes i `G.lr`.
  - *Inn (fra konkurranseappen, uten å gå via Lærerrommet først):* Startskjermen viser «📚 Hent klasse fra Lærerrommet» når ingen lag er hentet ennå (`lrBox`, `pickKlasse()`). Trykk åpner `https://laererrommet.vercel.app/poeng/velg-klasse?fag=<fag>&sett=<sett>` i en ny fane (`window.open`, navn `lr_velg_klasse`). Der velger læreren klasse i et nedtrekk og trykker «Bruk denne klassen» - den fanen sender så lagene tilbake med `window.opener.postMessage({source:"laererrommet",type:"lr",payload:...}, LR_URL)`, konkurranse.html lytter med `window.addEventListener("message", ...)` (sjekker `ev.origin===LR_URL`) og kjører samme `parseLr`/`applyLr` som #lr-varianten over. Ingenting går om noen server eller til github-siden - bare browser-til-browser mellom de to fanene.
  - *Ut:* Lærervisningen (bak PIN) har «📤 Send til Lærerrommet», som åpner `https://laererrommet.vercel.app/poeng/importer#d=<json>` (tittel, fag, tema, classId, dato, lag med lagpoeng og elever med egne poeng). Der kobler læreren deltakerne til elever, velger «lag + egne / bare lag / bare egne» og skalering (÷1/÷10/÷100) og lagrer. Poengene havner under hver elev (Tilbakemeldingslogg → elev → «Poeng per fag»).
  - Lærerrommet sender også hele klassen (`alle`). Har klassen ingen grupper, blandes lagene automatisk. «🎲 Bland lagene» på startskjermen fordeler alle navn tilfeldig på valgt antall lag (hele klassen fra Lærerrommet, ellers navnene i feltene).
  - Under spillet: klikk på et lag → «⭐ Ekstrapoeng» til elever som utmerker seg positivt (vises for klassen). Atferd ± gis bare i lærervisningen (bak PIN) og sendes som egen kategori «atferd», merket med konkurransen.
  - **Resultatarkiv** (`konk_resultater`, maks 60, bare i lærerens nettleser): ferdige spill (og avbrutte spill når et nytt startes) huskes med dato og status «sendt/ikke sendt». «📁 Tidligere resultater» på startskjermen sender senere.
  - Poengmodell i Lærerrommet (forslag fra Eirik 25.11.2026): 1. plass 10, 2. plass 7, 3. plass 5, øvrige 3 poeng per elev, ⭐ = +2. Læreren kan endre alt før lagring.
  - Ingen elevnavn, poeng eller nøkler ligger i repoet – bare koden og adressen til Lærerrommet. Knappen ligger kun i lærervisningen.
- **Alle konkurranser i menyen:** settmenyen viser settene i faget øverst og standardsett fra andre fag under «Andre fag» (bytter da `fag` i adressen). Åpnes det tomme grunnsettet i et fag med ferdige sett, vises de som store knapper («Velg en ferdig konkurranse»).
- **Standardsett nå:** `samfunnsfag-forste-verdenskrig` (SKYTTERGRAVEN), `samfunnsfag-frontlinjen` (FRONTLINJEN, 50 spm., fra lærerspillet – tre fakta rettet: Verdun/Somme = drepte *og* sårede, Italia erklærte først krig mot Østerrike-Ungarn), `samfunnsfag-kalde-krigen` (JERNTEPPET), `krle-hinduismen` (YUGA, 55 spm., fra lærerspillet), `krle-hinduismen-s8-12` (YUGA – side 8–12, 55 spm. som bare dekker Horisonter 9 s. 8–12: dharma, samsara, karma, atman, moksha, dagligliv, respekt for alt levende – ønsket av Eirik 04.12.2026, eget kort på krle/hinduismen/index.html), `norsk-sinna-mann` (SI FRA), `norsk-aust-vagoy` (TROSS), `norsk-virkemidler` (TOLKNINGSKAMPEN, 60 spm., ikke knyttet til én bestemt tekst - motiv/tema, budskap, kontraster, besjeling/personifikasjon, skildring, sammenligning/metafor og flere virkemidler som allitersjon/symbol/ironi/overdrivelse, ønsket av Eirik 30.11.2026), `samfunnsfag-nyheter-host-2026` (NYHETSKAMPEN, 100 spm. på nivå for 14-åringer (korte spørsmål, kjente ord, tydelige feilalternativer), 8 kategorier: Nyheter: verden, Nyheter: Norge, sport og kultur, Samfunnsfag, KRLE, Matte, Norsk, Kroppsøving, **Leseforståelse** (ny 04.12.2026 - 5 leseoppgaver bygget på ekte, kildesjekkede nyhetssaker fra okt.–nov. 2026: Nobels fredspris til Navi Pillay, klimatoppmøtet COP31, SAS-datalekkasjen, PST/lovforslag om russisk spionasje; bevisst utelatt våpenhvile-saken i Gaza pga. rask bevegelse i dødstall/status) – nyheter fram til 26.11.2026, kildesjekket; **går ut på dato** – lag et nytt sett `samfunnsfag-nyheter-<periode>` neste gang i stedet for å endre dette), `tverrfaglig-8-klassing` («Er du smartere enn en 8.-klassing?», 60 spm., 8 kategorier: Matte (mest statistikk/sannsynlighet, MAT01-06), Naturfag (NAT01-05), Samfunnsfag (SAF01-05), Norsk (NOR01-08), Engelsk (ENG01-06), Musikk (Michael Jackson + Groruddalen-rapere Hkeem/Don Martin - kun kildebekreftede artister brukt), Allmennkunnskap, Leseforståelse (oppdiktede/generiske tekster, ikke ekte nyheter - egen fag `tverrfaglig/8-klassing/`, ønsket av Eirik 04.12.2026). YUGA-kort på krle/hinduismen/index.html, FRONTLINJEN-lenke på WWI-kartsiden.
- **Lærerrommet speiler portalen** på siden /laeringsportalen (src/lib/portal/katalog.ts i laererrommet-repoet): alle verktøy per fag/tema og alle konkurranser, startes med klasse og grupper. **Nye temaer, verktøy eller standardsett må også legges inn i katalog.ts der.**
- Sluttskjermen viser settets egen «Melding på sluttskjermen» (`slutt`), ikke en fast tekst.
- Merk: raw.githack.com er et delt nettsted, så det som ligger i localStorage der, kan i prinsippet leses av andre sider på samme adresse. Når portalen flyttes til egen adresse (Vercel), er dette løst.

### Samfunnsfag – Den kalde krigen (`samfunnsfag/kalde-krigen/`)
- Bygger på trinnets forberedelseshefte til skriftlig prøve (6 læringsmål + fagbegreper). `index.html` har to kort: **Reisen** og **Konkurranse – JERNTEPPET** (`sett=samfunnsfag-kalde-krigen`).
- `reisen.html` – «Den kalde krigen – en reise i 13 stasjoner»: samme zoommotor som krle/hinduismen/reisen.html (stasjon → læringsmål vises i panelhodet). Stasjoner: `hva-er`, `truman`, `ideologi`, `blokker`, `vapen`, `propaganda`, `tyskland`, `korea`, `vietnam`, `cuba`, `afghanistan`, `slutten`, `quiz` (15 spørsmål). Begrepsbanken følger heftets begrepsliste. localStorage-prefiks: `kaldkrig_`.
- Standardsett: `verktoy/sett/samfunnsfag-kalde-krigen.json` – 66 spørsmål, én kategori per læringsmål + «Fagbegreper». Fakta og definisjoner følger heftets tekster og begrepsliste.

### Norsk – Virkemidler i bildebok – Sinna Mann (`norsk/sinna-mann/`)
- Bildebok av Gro Dahle (tekst) og Svein Nyhus (bilder), Cappelen 2003. Fokus: kontrast, besjeling, personifikasjon, sammenligning, metafor, motiv og tema.
- `index.html` har ett kort: **Konkurranse** (`sett=norsk-sinna-mann`).
- **Standardsettet ligger fast i portalen:** `verktoy/sett/norsk-sinna-mann.json` (62 spørsmål, 7 kategorier, *uten* bilder fra boka – 📖-spørsmål ber læreren vise oppslaget). Lastes automatisk når nettleseren ikke har en egen versjon.
- Versjonen **med** Eiriks bilder fra boka finnes privat som SI FRA på claude.ai (se 7) og som fila `sinna-mann-konkurranse.json` hos Eirik. **Disse bildene skal aldri legges i repoet** (opphavsrett).

### Norsk – Dikttolkning – «Aust-Vågøy» (`norsk/aust-vagoy/`)
- Øving til tentamen (skriveramme: innledning · hoveddel med motiv og tema, oppbygging, virkemidler · avslutning med budskap). Diktet av Inger Hagerup (1905–1985), skrevet etter Lofotraidet 4. mars 1941, spredt illegalt, utgitt i «Videre» 1945.
- `index.html` har ett kort: **Konkurranse – TROSS** (`sett=norsk-aust-vagoy`). Standardsett `verktoy/sett/norsk-aust-vagoy.json`: 61 spørsmål, 7 kategorier (Bakgrunn, Motiv og tema, Oppbygging, Gjentakelse og kontrast, Bilder og lyd, Lyrikkbegreper, Skriverammen), 500 og lyn 5 med fem alternativer.
- **Diktet er opphavsrettsbeskyttet (Hagerup døde 1985): legg aldri hele diktet eller hele strofer i repoet.** Bare korte sitater; elevene leser diktet på arket. Modellteksten etter skriverammen ligger som dokument på claude.ai (se 7).

### Norsk – Språklige virkemidler (`norsk/virkemidler/`)
- Generelt øvingsverktøy, **ikke knyttet til én bestemt tekst** - i motsetning til Sinna Mann og Aust-Vågøy over. Ment som oppvarming/repetisjon før man analyserer en hvilken som helst tekst i timen.
- `index.html` har ett kort: **Konkurranse – TOLKNINGSKAMPEN** (`sett=norsk-virkemidler`). Standardsett `verktoy/sett/norsk-virkemidler.json`: 60 spørsmål, 7 kategorier (Motiv og tema, Budskap, Kontraster, Besjeling og personifikasjon, Skildring, Sammenligning og metafor, Flere virkemidler - allitersjon/symbol/ironi/overdrivelse/gjentakelse).
- Besjeling og personifikasjon er bevisst presentert som stort sett synonyme virkemidler (slik de ofte brukes i ungdomsskolen), ikke som to skarpt atskilte begreper - det finnes ikke full faglig enighet om et skarpt skille.

## 7. Lærerressurser som IKKE ligger her (bare lenker for Eirik – aldri til elevene)

Disse ligger privat på claude.ai (krever Eiriks innlogging):
- **YUGA – begrepskampen (lærerspill, 2–8 grupper, elevnavn, elevpoeng bak PIN):** https://claude.ai/artifact/PKupCR918BZG6BtdT3pJxP
  – skjebnehjul (velg selv, tilfeldig gruppe, lynrunde, dobbel karma, Lakshmis gave), 6 kategorier × 5 vanskelighetsgrader (100–500) + lynspørsmål, runder = yugaer (Satya→Treta→Dvapara→Kali, vanskeligere for hver), 500 i Kali yuga = stjel 300 poeng, kraftkort (Ganesha 50/50, Hanuman nytt forsøk, Vishnus skjold), angre, lagring, lærervisning med kopi til Excel. Fasit er gjennomgått.
- **Samsara – kappløpet mot moksha (lagspill på storskjerm):** https://claude.ai/artifact/3zn6aPMhuvu1v4K46A2NFQ
- **FRONTLINJEN – kunnskapskampen, første verdenskrig (lærerspill, samme mekanikk som YUGA):** https://claude.ai/artifact/S8tATzQpKh4FrqKU6L7hJZ
  – skjebnehjul (velg selv, tilfeldig lag, lynrunde, storoffensiv ✖️2, forsyninger), 5 kategorier (Årsaker og allianser, Krigføring og teknologi, Norge og hjemmefronten, Den russiske revolusjonen, Fredsoppgjøret) × 5 vanskelighetsgrader (100–500) + lynspørsmål, runder = krigens faser (1914→1915–16→1917→1918, vanskeligere for hver), 500 i 1918-fasen = angrip og stjel 300 poeng, maktkort (Speiderrapport 50/50, Feltlegen nytt forsøk, Skyttergraven stopper angrep), elevnavn/PIN/lærervisning identisk med YUGA. Fasit bygger på samme kilder som samfunnsfag/forste-verdenskrig/ (Arena 9, trinnets PowerPoint).
- **SI FRA – virkemiddelkampen om «Sinna Mann» (lærerspill med bilder fra boka):** https://claude.ai/artifact/4cJ5Jj4NspgDBA68hLxoeV – samme innhold som importfila til konkurransemalen.
- **TROSS – diktkampen om «Aust-Vågøy» (Inger Hagerup):** https://claude.ai/artifact/Wo3qEWX8yEuEnKE2ni1GH1 (privat versjon med hele diktet; portalversjonen er standardsettet over)
- **Diktanalyse: «Aust-Vågøy» – modelltekst etter skriverammen (dokument):** https://claude.ai/artifact/VT88GH7L2oeodKswXAUp9n
- **Åttukersplan (dokument):** https://claude.ai/artifact/4sW9FBbQJ1BJwH3dg3fMnQ
- **Første versjon av Reisen (claude.ai):** https://claude.ai/artifact/P4YMx4XFx8KGyRCaRp8UtR og Begrepsreisen: https://claude.ai/artifact/HkXQb5qe4h8pgsATXSDYFW – **repoet er nå hovedversjonen**; gjør endringer her.
- **PowerPoint «Hinduismen på 5 minutter»** (`Hinduismen_begreper.pptx`, 11 lysbilder, egne illustrasjoner, manus i notatene) – levert til Eirik som fil.

Hvis lærerspill skal videreutvikles i Claude Code: legg dem i et **privat** repo (aldri dette).

## 8. Stil
- Varme farger for KRLE/hinduismen (safran `#e8871e`, rødbrun `#8c2f39`, gull), mørk nattehimmel for spill. Samfunnsfag/WWI har sin egen stil – behold den.
- Overskrifter: Fraunces (serif), brødtekst: Nunito. Store, tydelige knapper; tastatursnarveier der det passer.
- Hver oppgave gir forklaring etter svar, så elevene lærer underveis.
