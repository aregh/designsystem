# design.md — designmal for Kjernekaren-universet

Éin kjelde for visuelle avgjerder på tvers av **kjernekaren.no**, **thecoremodel.com**,
**kontekstarkitektur.no**, presentasjonar, SoMe og trykk.

Maskinlesbare verdiar bur i `styles.css` → `tokens/`. Denne fila forklarer *kvifor*, og
avgjer det tokens ikkje kan uttrykke. Ved konflikt: tokens er sanninga, denne fila er intensjonen.

---

## 1. Grunnidé

Kjernemodellen er kjernen i det visuelle konseptet. Elementa i modellen (trekant, kvadrat,
sirkel, piler, vimpel) er brand-grafikken, og fargane deira har meining. Resten av uttrykket
er så flatt og nøytralt som mogleg, slik at modellen får vere det som ber identiteten:
flate pastellflater, svart tekst, éi skrift, ingen skuggar, ingen runde hjørne, ingen animasjon.

Tonen er første person eintal — Are sjølv snakkar. Varm, direkte, uhøgtideleg, sjølvsikker.

**Klistremerkene (Are 22.12.2026).** Ny kjernekaren.no, tilbod og lysark følgjer denne retninga:
eit ekte foto av Are i arbeid, ein kort tittel på to kvite striper og høgst eitt klistremerke
med ei form frå modellen. Temaet heiter `.tema-kvit`, og reglane står i §4 og §5. Sjølve
Kjernemodellen er ikkje teikna om. Nettstadene som ligg ute, er uendra til dei blir lagde om.

## 2. Farge

### Kjernemodell-fargane (har meining)
| Element | Form | Farge |
|---|---|---|
| Målgruppe | Trekant | Rosa `#FFD2E7` |
| Brukeroppgaver | Kvadrat | Grønn `#BCF17D` |
| Mål | Sirkel | Blå `#AEEBFB` |
| Veier inn | Pil høgre | Laks `#FD9F78` |
| Kjerneinnhold | Rektangel | Gul `#FFE484` |
| Veier videre | Vimpel-pil | Lilla `#E6B0F9` |

Desse skal berre brukast der fargekodinga passar. Ikkje grønt når det handlar om
forretningsmål.

### Flatetema — éin flatefarge per nettstad
| Nettstad | Klasse | Flate | Hentetekst | Badge | Knapp |
|---|---|---|---|---|---|
| ny kjernekaren.no, tilbod og lysark | `.tema-kvit` | `#FFFFFF` | kvite striper på foto (§4) / gul på flata | blå `#AEEBFB` | lilla vimpel `#E6B0F9` |
| dagens kjernekaren.no, til den nye er publisert | `.tema-groenn` | `#BCF17D` | grøn på foto / gul på flata | blå `#AEEBFB` | laks `#FD9F78` |
| thecoremodel.com | `.tema-gul` | `#FFE484` | grøn `#BCF17D` | blå `#AEEBFB` | laks `#FD9F78` |
| kontekstarkitektur.no | `.tema-blaa` | `#AEEBFB` | grøn `#BCF17D` | gul `#FFE484` | laks `#FD9F78` |
| bok-sider (alle) | `.tema-rosa` | `#FEC4B2` | grøn `#BCF17D` | blå `#AEEBFB` | svart, kvit tekst |
| innhaldstunge sider | `.tema-gul-lys` | `#FEF2AE` | grøn `#BCF17D` | blå `#AEEBFB` | laks `#FD9F78` |

**Prinsipp:** når ein kjernemodell-farge er brukt som heil sideflate, er element-tydinga
suspendert for den flata. Fargekodinga gjeld då berre inne i sjølve modell-grafikken.

**Reglar:**
- Badgen har aldri same farge som flata.
- Hentetekst-boksen ligg normalt oppå eit foto og kan då ha same farge som flata (han har
  kontrast mot biletet). På dagens kjernekaren.no er han grøn. Ligg boksen derimot
  direkte på sideflata, må han skifte: gul `#FFE484` på grøn flate.
- I `.tema-kvit` står tittelen på kvite striper i staden for i ein boks. Den gule boksen er
  spart til kjernen: éin per dokument eller side.
- Maks to flatefargar per side. I `.tema-kvit` er det kvitt og lys gul `#FEF2AE`.
- Knappen er lilla vimpel `#E6B0F9` i `.tema-kvit` (Are 22.12.2026) og laks `#FD9F78` i dei
  andre temaa, alltid med svart tekst. På rosa flate er han svart med kvit tekst.
- Grå `#EAEAEA` er ikkje ein brandfarge. Berre nøytrale plassholdarar og disabla felt.
- Stjernefargen `#E8A33D` er sampla frå kursrangeringane og finst berre der.
- Tekst er svart. Kvit tekst er berre lovleg på svart flate. Unntak: avsendar og dato rett på
  Urke-biletet på tittelsliden (§8).

## 3. Typografi

Éi skrift: **Work Sans**, sjølvhosta som woff2 i `fonts/` (latin, dekkjer æøå, lisens SIL OFL 1.1) via `@font-face` i `tokens/fonts.css`. Ingen kall til Google Fonts. Alternativ ved behov: Noto Sans, Open Sans.

Kontrast kjem frå **vekt**, ikkje storleik:
- **400** all mengdetekst
- **800** alle titlar og utheva tekst
- **600** berre sperra versal-etikettar (`DIGITALT KURS 18. SEPTEMBER`)

500 og 700 finst ikkje i systemet.

| Rolle | Mobil → desktop |
|---|---|
| display | 40 → 64px |
| h1 | 32 → 44px |
| h2 | 24 → 30px |
| h3 | = brødtekst, vekt 800 |
| brødtekst | 18 → 21px |
| liten | 17px |
| etikett | 15px (absolutt minstemål) |

Setnings-casing overalt. Versalar berre i eyebrow-etikettar.

## 4. Form og element

- Skarpe hjørne. Radius 0. **Einaste unntak:** sirkel-badge, klistremerke, karusell-prikkar og
  boblene i talarpresentasjonen (§8).
- Ingen skuggar, ingen gradientar, ingen omriss-knappar.
- Foto alltid firkanta, aldri runda, aldri beskore til fast høgd i flyt.
- Delelinjer: tynn heilsvart strek. Ingen halvgjennomsiktig svart — det gir ulik farge på
  kvar flate.
- Sirkel-badge er signaturelementet: farga sirkel, feit svart tekst, brukt til dato/USP. Han
  står rett, på ei flate, og det er høgst éin per flate. Ligg sirkelen på skrå på eit foto,
  er han eit klistremerke (under).
- Ikonografi: ingen ikonbibliotek. Unicode (`∨` `+` `★` `"`) og tekst-smiley `:-)`.
  **Aldri emoji.**
- Ingen animasjon.
- **Tredjeparts-embeds** (Spotify, YouTube, påmeldingsskjema) kan ikkje stylast og er eit
  godkjent unntak: dei får behalde sine eigne fargar og runde hjørne. Ikkje bygg falske
  kopiar av dei i brandfargar — det blir feil på to måtar samtidig. Gi dei `title`,
  `loading="lazy"` og luft rundt.

### Striper og klistremerke

Avgjort av Are 22.12.2026. Gjeld `.tema-kvit`. Klassane ligg i `tokens/klistremerke.css`, og
`guidelines/klistremerke.html` viser eit døme på PC og mobil.

1. **Tittelen på eit foto står på to kvite striper** (`.kk-striper`): rette, svart tekst i vekt
   800, den andre rykt inn. Dei dekkjer aldri ansikt, hender eller det Are viser fram. Har
   fotoet ikkje ledig plass, bit første linja i nedre venstre hjørne, og resten står under.
   Ein lang tittel på lysark står kvit rett på Urke-biletet i staden (§8).
2. **Høgst eitt klistremerke per flate** (`.kk-merke`). Unntaka står i tabellen under.
3. **Klistremerket ligg på foto**, 5–8 grader på skrå. På rein flate står formene rett.
4. **Forma betyr det ho betyr i Kjernemodellen** (§2). Berre den blå sirkelen er fri, til
   dømes til «Tenk først!».
5. **Teksten på merket er minst 16px på mobil.** Då må sirkelen vere minst 80px.
6. **Pila er stump og peikar på noko** (`--form-pil`, spissen er om lag 1/8 av lengda).
7. **Bokstavane er Are sine eigne eller Work Sans.** Inga anna handskrift.
8. **Fotoet er ekte og skarpt.**

| Flate | Klistremerke | Kven |
|---|---|---|
| Framside | 1 | Are 22.12.2026 |
| Lysark og karusell | 1 | framlegg |
| Kurs og arrangement | opptil 3 | framlegg |
| Tilbod og rapport | 0 | framlegg |
| Undersider på nettstaden | 0 | framlegg |

**Framlegg frå Claude, som kan justerast:** tala som er merkte i tabellen, måla (5–8 grader,
innrykk, 16px og 80px, fast spiss på 1,6em) og kvitt med lys gul som flate nummer to.

## 5. Handlingshierarki

| Nivå | Uttrykk | Bruk |
|---|---|---|
| 1 | Lilla vimpel i `.tema-kvit`, laks-knapp med skarpe hjørne i dei andre temaa. Svart tekst, vekt 800 | Hovudhandling. **Maks éin per sideseksjon.** |
| 2 | Svart understreka tekstlenke, vekt 800, brødtekst-storleik | Kort, oversikter, eksterne kjøpslenker |
| 3 | Svart understreka inline-lenke, vekt 400 | I løpande tekst |

Ingen sekundærknapp, ingen ghost-knapp, ingen ikon eller pilteikn i knappar. Trykkflate minst 48px.

**Vimpelknappen (Are 22.12.2026).** Lilla er «Vegar vidare» i Kjernemodellen, så knappen er ein
lilla vimpel. Same form og same ord for same handling overalt, til dømes «Book ein kaffiprat».
Spissen er fast (1,6em, `--form-vimpel`), så teksten ikkje blir kutta på lange knappar. Bruk
komponenten `Button`, eller `--knapp-flate`, `--knapp-tekst`, `--knapp-form` og `--knapp-luft`
frå temaet. Då skiftar knappen utsjånad med temaet, utan eigne fargar i koden.

Lenker er alltid svarte med underline — også i footer. Hover: tjukkare underline.

## 6. Layout og responsivitet

- Tekstkolonne `max-width: 620px`. Innhaldsbreidd 900px. Side 1100px.
- To-kolonne-oppsett: tekst `flex:1 1 440px; max-width:620px; min-width:0`, sidekolonne
  `flex:0 1 260px`. **Ikkje** `auto-fit`-grid når kolonnane har ulik vekt — det gir 50:50.
- Sidemarg `clamp(20px, 5vw, 48px)`, aldri null.
- Brekkpunkt 600 / 900 / 1200px. Hamburgermeny under 600px.
- Store luftrom mellom seksjonar: `clamp(48px, 9vw, 96px)`.
- Test 320 / 375 / 768 / 1440px. Aldri vassrett skroll.

## 7. Tilgjengelegheit

- Logoen (ordmerket «Are Halland») er alltid lenke til forsida.
- Nav-lenker er heilsvarte. Aktiv side: vekt 800 + underline + `aria-current="page"`.
  **Aldri `opacity`** — det bryt kontrastkravet.
- Ekte `<a>` / `<button>`, aldri `<span>` med klikk.
- `:focus-visible`: 3px outline med 2px offset i `--fokusring`, blå i dei fleste temaa og svart
  i `.tema-kvit`. Skal ikkje overstyrast. Vimpelknappen er unntaket: forma klipper bort ringen,
  så han snur til svart med kvit tekst (`tokens/klistremerke.css`).
- Kontrast ≥ 4,5:1 (≥ 3:1 for tittelstorleik).
- Éin `<h1>` per side. `<main>`, `<nav aria-label>`, `<time datetime>`.

## 8. Presentasjonar

1280×720. Same flatetema som nettstaden det gjeld.

- **Ingen fargekoding i kulepunkt.** Punktmerke er små svarte kvadrat (16×16px). Farga
  punkt gir falsk meining og bryt kjernemodell-kodinga.
- **Underpunkt:** eitt nivå ned, innrykk 38px, punktmerke er ein liten svart strek
  (16×3px) i staden for kvadrat, og teksten går frå 32px til 26px. Aldri meir enn to nivå
  på ein slide — treng du tre, er det to slides.
- Titlar 52–110px vekt 800, punkttekst 32px vekt 400, underpunkt 26px. Aldri under 24px.
- **Høgst eitt klistremerke per slide** (§4). Ei boble på eit skjermbilete tel som merket på
  den sliden.
- Bilete-malar: heildekkande foto med tittel på to kvite striper, delt flate (foto/tekst),
  tredelt bilderad. Alle bilete er utbyttbare — dra eit nytt foto rett inn i plassen.
- **Første slide i alle presentasjonar har Urke-biletet** (`assets/urke-fra-saksa.jpg`, Hjørundfjorden sett frå Saksa): heildekkande, med tittelen på to kvite striper og avsendar og dato i kvitt under (`slides/tittel-bilete.html`, `slides/tale-tittel.html`, `.slide.forside` i `slides/rapport.css`). To korte linjer, 20–24 teikn kvar. Er tittelen lengre, står han kvit rett på biletet, slik Are har gjort det før (1.12.2026): `slides/tale-tittel-lang.html`.
- Malar: `slides/tittel.html`, `tittel-bilete.html`, `seksjon.html`, `punktliste.html`,
  `nokkeltall.html`, `bio.html`, `utfordring.html`, `venn.html`,
  `bilete-heildekkande.html`, `bilete-delt.html`, `bilete-tredelt.html`.

### Rapportpresentasjon

Seks slidetypar for å legge fram ein rapport, med felles stil i `slides/rapport.css`.
Dei les berre CSS-variablar frå tokens (ingen hex i filene), så eit byte frå
`tokens/*.css` til `tokens.json` krev ingen endring i slidane. Flatetema blir sett med
`data-theme` og tema-klasse på `.slide`.

| Fil | Bruk |
|---|---|
| `slides/funn.html` | Eitt funn per slide. Tittelen er funnet som heil setning, grunnlaget står nedst. |
| `slides/sitat.html` | Brukarsitat, ordrett og kort. Avsendar er rolle og stad, ikkje namn. |
| `slides/metode.html` | Kva funna byggjer på: to til fire metodar med tal. |
| `slides/tilraadingar.html` | Tre til fem nummererte tilrådingar, kvar byrjar med verb. |
| `slides/les-rapporten.html` | Rapporttittel, kort adresse, éin nivå 1-knapp og QR-kode teikna frå same adresse (`data-url`). |
| `slides/neste-steg.html` | Kva, kven og når. Maks fem rader. |

Kjernemodell-fargane blir ikkje brukte på rapportslidane: nummer, tal og rader er svarte.
QR-feltet er kvitt (`--felt-flate`) og tel som flate nummer to.

### Talarpresentasjon (Are sin stil)

Når Are held presentasjonen sjølv og snakkar fritt, gjeld denne stilen i staden for
flatetemaet (avgjort av Are 27.10.2026). Slidane gir bodskapen og viser bevisa, dei
forklarer ikkje: éin tanke per slide, 20–30 slidar til 15 minutt. Felles stil i
`slides/tale.css`, mal i `templates/tale/`, instruks for Claude Design i aregh/kjernekaren
(`Innhald/Presentasjonar/Instruks-Claude-Design-presentasjon.md`).

| Slidetype | Fil | Flate |
|---|---|---|
| Tittel | `slides/tale-tittel.html` | Urke-biletet heildekkande, tittel på to kvite striper |
| Lang tittel (over om lag 40 teikn) | `slides/tale-tittel-lang.html` | Urke-biletet heildekkande, kvit tittel rett på biletet |
| Om meg | `slides/tale-om-meg.html` | Kvit |
| Opningsspørsmål | `slides/tale-opning.html` | Skjermbilete med boble |
| Bodskap, overgang, «#1 …», spørsmål | `slides/tale-bodskap.html` | Lys grøn (`--bakgrunn-groenn-lys` `#E7FADA`) |
| Sitat | `slides/tale-sitat.html` | Lys grøn |
| Skjermbilete med boble | `slides/tale-skjermbilete.html` | Kvit, boble blå (`--farge-blaa`) |
| Liste | `slides/tale-liste.html` | Kvit |
| Kjernemodellen | `slides/tale-kjernemodellen.html` | Kvit, modellfargane berre i figurane |
| Avslutning | `slides/tale-avslutning.html` | Blå |

Storleikar på 1280×720: tittel 85px på striper og 103px rett på biletet, bodskap og sitat
64px, slidetittel 45px, liste 36px med linjehøgd 1,8, boble 274px med tekst 25px.

**Unntak frå resten av systemet** (berre i talarpresentasjonen):
- **Fire flater i same presentasjon**, men kvar slide har éi flate, pluss bobla. Maks to
  flatefargar per slide gjeld framleis.
- **Runde bobler** på skjermbilete. Same unntak som sirkel-badgen: blå fyll, tynn lys grøn
  kant, tekst 25px vekt 400, midtstilt.
- **Kvit tekst direkte på Urke-biletet** på tittelsliden: avsendar og dato, og tittelen når
  han er for lang til to striper.
- **Lys grøn `#E7FADA`** er ein eigen presentasjonsflate, ikkje ein kjernemodell-farge.

Resten gjeld som før: radius 0 utanom boblene, ingen skuggar, gradientar eller animasjon,
svart tekst, vekt 400/800 (600 berre versal-etikettar). Google Slides har ikkje vekt 800,
så der blir «feit» 700. Sitat står ordrett på språket dei vart sagde på, med rolle eller
kjelde, aldri namn på testdeltakarar.

### Lang rapport med drilldown

`templates/rapport/` er malen for ein lengre rapport som blir lagd fram som presentasjon.
`presentasjon.html` set saman rapportslidane, og kvar slide kan ha éi nivå 2-lenke
(`.drilldown`) til rett seksjon i `rapport.html` (`#funn-2`, `#metode` …). Rapporten lenkjer
tilbake med nivå 3-lenker. Begge les berre token-variablar. Sjå `templates/rapport/README.md`.

### Langlesing med kommentering

`templates/langlesing/` er malen for bokkapittel, essay og lange artiklar på nett. Han byggjer
på rapportmalen (`templates/rapport/rapport.css`) med lys gul flate og gul innhaldsliste.
Lesarar kan kommentere i teksten: eit kvitt kvadrat med svart strek og `+` ved avsnittet, og
nivå 1-knappen «Kommenter» under markert tekst. Knappane opnar kommentarfeltet til Claude og
er skjulte der det ikkje finst. Sida teiknar ingen eigne kommentarlister eller pins.
Sjå `templates/langlesing/README.md`.

## 9. Innhald og språk

- **Nynorsk** på kjernekaren.no og kjernemodellen.no. **Bokmål** inne i modell-elementa
  («Hvem lager vi løsningen for?»). **Engelsk** på thecoremodel.com.
- Første person eintal. Lesaren er «du».
- Tone-markørar: utropsteikn («Vi snakkast!»), tekst-smiley `:-)`, retoriske spørsmål som
  mellomtitlar («Har du spørsmål om kurset?»).
- CTA-språk konkret og lågterskel: «Gå til påmelding», «Book ein kaffiprat»,
  «Hald meg oppdatert!».
- Truverde gjennom tal og namngjevne sitat med tittel og firma.
- Ingen marketing-floskler. Ingen filler.

## 10. Filer

| Fil | Innhald |
|---|---|
| `styles.css` | éi importlenke — hentar alle tokens |
| `tokens/colors.css` | palett + semantiske alias |
| `tokens/flater.css` | flatetema per nettstad |
| `tokens/klistremerke.css` | striper, klistremerke, formene til vimpel, pil og trekant, og fokus på vimpelknappen |
| `tokens/typography.css` | skrift, flytande skala, vekter |
| `tokens/spacing.css` | rom-skala, breidder |
| `tokens/responsiv.css` | brekkpunkt, reset, fokus, hjelpeklassar |
| `guidelines/*.html` | spesimenkort (farge, type, former, flatetema, handlingshierarki, striper og klistremerke, responsiv, sidemalar) |
| `components/core/` | Button, TextLink, CircleBadge, StarRating, Accordion, Quote, TestimonialCard, TextField, NewsletterForm, KursKort, BloggKort, Paginering, Innhaldsliste |
| `components/navigation/` | SiteHeader, SiteFooter |
| `slides/` | presentasjonsmalar |
| `templates/langlesing/` | bokkapittel og lang artikkel med kommentering i teksten (byggjer på `templates/rapport/`) |
| `referanse/Referansekatalog.dc.html` | Referansekatalog – presentasjon (MAL 2025) og 51 referansebilete frå Google Drive, gruppert etter tema. |
| `brief-nettstad-oppdatering.md` | feilliste + akseptkriterium for kjernekaren.no |
| `brief-implementering-kjernekaren.md` | implementeringsbrief |

Kjelde for referansekatalogen: https://drive.google.com/drive/folders/1Ip7OOytKBsNrhMOd7IV50IykFTws8eqF

## 11. Opne spørsmål

- kontekstarkitektur.no får same tema som kjernekaren.no (`.tema-kvit`) når nettstaden blir
  lagd om. Den blå varianten blir ståande til då.
- Skal kjernemodellen.no og thecoremodel.com òg få den lilla vimpelen? Dei har laks-knapp no.
- Skal fokusringen vere svart i alle temaa? Den blå har 1,0–1,3:1 mot dei lyse flatene, og
  kravet er 3:1. I `.tema-kvit` er han alt svart.
- Meir farge i rapportane er under arbeid. Rapportmalen er ikkje endra enno.
- Skal `/kurs-og-foredrag` migrerast bort frå Wix som del av oppdraget?
- Skal kjernemodellen.no og kjernekaren.no dele flatefarge, eller skiljast?
