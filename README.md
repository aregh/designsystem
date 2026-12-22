# Kjernekaren / Kjernemodellen — designsystem

Designsystem for universet rundt **kjernemodellen**: metoderammeverket utvikla av Are Halland
("Kjernekaren"), formidla gjennom nettsidene **kjernemodellen.no** (norsk) og
**thecoremodel.com** (engelsk), kurs, masterclasses, SoMe-flater og boka
*"Kjernemodellen – et praktisk verktøy for å lage bedre digitale tjenester"* (Kraft forlag, 2021).

## Kjelder
- GitHub: **https://github.com/aregh/designsystem** (hovudkjelda for dette prosjektet — utforsk repoet
  direkte for meir kontekst). Implementasjonsrepo: https://github.com/aregh/kjernekaren-no,
  https://github.com/aregh/thecoremodel-com, https://github.com/aregh/kontekstarkitektur-no
- Google Drive-mappe med presentasjon (MAL 2025) og 51 referansebilete (berre lenkja, ikkje kopiert inn): https://drive.google.com/drive/folders/1Ip7OOytKBsNrhMOd7IV50IykFTws8eqF
- Skjermbilete av kjernemodellen.no (heim, kurs, masterclass, tenester/ekspertevaluering, om meg)
- Skjermbilete av thecoremodel.com (resources, training, book)
- Utdrag frå designmanualen (typografi, farger, elementer, konsept) — sjå `uploads/`
- SoMe-malar (kursoppslag på gul flate med blå datosirkel)
- Fargepalett oppgitt av eigaren: rosa FFD2E7, grønn BCF17D, blå AEEBFB, rød FD9F78, gul FFE484, lilla E6B0F9

**Rettingar frå eigaren:** Målgruppe er **rosa trekant** (designmanualen seier feilaktig grå;
grå er berre nøytral flate / s-kv-versjonen av kjernearket).

## Konsept (frå designmanualen)
Kjernemodellen er kjernen i det visuelle konseptet. Elementa i modellen er gjort visuelt
distinkte og tilpassa bruken. Heile eller delar av kjernemodellen skal fungere og vere visuelt
gjenkjenneleg på eiga hand. Modulariseringa gjer at elementa kan fokuserast kvar for seg,
eller settast inn i større samanheng som brukarreiser.

Elementa og fargane deira:
| Element | Form | Farge |
|---|---|---|
| Målgruppe | Trekant | Rosa #FFD2E7 |
| Brukeroppgaver | Kvadrat (6 på standard kjerneark) | Grønn #BCF17D |
| Mål | Sirkel (stor for hovudmål) | Blå #AEEBFB |
| Veier inn | Pil høgre (3 på kjerneark) | Rød/oransje #FD9F78 |
| Kjerneinnhold | Stort rektangel (fleksibelt felt) | Gul #FFE484 |
| Veier videre | Vimpel-pil (3 på kjerneark) | Lilla #E6B0F9 |

Fargane skal **berre brukast der fargekodinga passar** — ikkje bruk t.d. grønfargen i
samanhengar der ein snakkar om forretningsmål.

## INNHALDS-FUNDAMENT (Content fundamentals)
- **Språk:** nynorsk på kjernekaren/kjernemodellen.no ("Eg", "frå", "tenester", "tretti år",
  "Vi snakkast!"), bokmål i sjølve modell-elementa ("Hvem lager vi løsningen for?"),
  engelsk på thecoremodel.com.
- **Stemme:** første person eintal — Are sjølv snakkar ("Eg har jobba med…", "Ring meg på…").
  Direkte, varm, uhøgtideleg og sjølvsikker. Lesaren er "du".
- **Tone-markørar:** utropsteikn ("Vi snakkast!", "Stop complicating – start collaborating!"),
  tekst-smiley `:-)` (aldri emoji), retoriske spørsmål som mellomtitlar
  ("Har du spørsmål om kurset?", "Klar for å kome i gang?").
- **CTA-språk:** konkret og lågterskel: "Gå til påmelding", "Book ein kaffiprat",
  "Hald meg oppdatert!", "Buy the book now".
- **Casing:** setnings-casing overalt; versalar berre i eyebrow-etikettar
  ("DIGITALT KURS 18. SEPTEMBER", "OSLO, 12.–13. mars 2026") og av og til eitt ord i tittel
  ("MASTERCLASS").
- **Truverde gjennom konkretisering:** tal ("over 1000 testpersonar", "30 års erfaring"),
  namngjevne sitat med tittel og firma, stjernerangeringar.
- **Ingen marketing-floskler**; punktlister med konkrete utbytte ("Dette får du:").

## VISUELLE FUNDAMENT
- **Klistremerkene (Are 22.12.2026):** ny kjernekaren.no, tilbod og lysark har eit ekte foto, tittelen
  på to kvite striper, høgst eitt klistremerke per flate og lilla vimpel som knapp (`.tema-kvit`).
  Reglane står i `design.md` §4 og §5. Sjå `guidelines/klistremerke.html`.
- **Flatt og skarpt:** ingen skuggar, ingen gradientar, ingen runde hjørne (unntak: sirklar).
  Reint flate pastellflater med svart tekst.
- **Sideflater (flatetema):** éin flatefarge per nettstad, resten av systemet er identisk.
  Ny kjernekaren.no, tilbod og lysark = kvit #FFFFFF (`.tema-kvit`), dagens kjernekaren.no = grønn #BCF17D
  (`.tema-groenn`, hentetekst grøn på foto / gul direkte på flata), thecoremodel.com = gul #FFE484
  (`.tema-gul`), kontekstarkitektur.no = blå #AEEBFB (`.tema-blaa`), bok-sider = rosa
  #FEC4B2 (`.tema-rosa`). Lys gul #FEF2AE (`.tema-gul-lys`) er framleis gyldig for
  innhaldstunge sider. Maks to flatefargar per side. Badgen har aldri same farge som
  flata; hentetekst-boksen kan ha det når han ligg oppå eit foto, men må skifte farge
  (`--hentetekst-paa-flate`) når han ligg direkte på sideflata. Når ein kjernemodell-farge er heil sideflate, er element-tydinga
  suspendert for flata — fargekodinga gjeld då berre inne i kjernemodell-grafikken.
  Sjå `tokens/flater.css` og `guidelines/flate-tema.html`.
- **Typografi:** éi skrift — **Work Sans** (open source, sjølvhosta i `fonts/`). Kontrast gjennom vekt,
  ikkje storleik: ExtraBold 800 for titlar, Regular 400 for mengdetekst. Unngå liten skrift
  ("romslig skriftstørrelse"). Alternativ: Noto Sans, Open Sans, Proxima Nova.
  Berre **to vekter** er i bruk (400/800); 600 er unntaket og berre til sperra
  versal-etikettar. Tokens: `--vekt-normal`, `--vekt-halvfeit`, `--vekt-ekstrafeit`.
  `--vekt-feit` er forelda alias for `--vekt-ekstrafeit` - bruk ikkje i ny kode.
  **h3 har same storleik som brødtekst** — skilnaden er vekta, ikkje storleiken.
- **Lenker:** alltid svarte med underline — også i footer og brødtekst. Hover: tjukkare underline.
- **Handlingshierarki (tre nivå, éin knapp):** Nivå 1 hovudhandling = lilla vimpel #E6B0F9 i
  `.tema-kvit`, laks-knapp #FD9F78 med skarpe hjørne i dei andre temaa. Svart tekst, maks éin per sideseksjon. Nivå 2 seksjons-/korthandling
  = svart understreka tekstlenke i vekt 800 (kurskort, oversikter, eksterne kjøpslenker).
  Nivå 3 = svart understreka inline-lenke i vekt 400. Ingen sekundær- eller ghost-knapp,
  ingen ikon eller pilteikn i knappar. På rosa flate er knappen svart med kvit tekst (laks på laks
  funkar ikkje). Sjå `guidelines/knapphierarki.html`.
- **Sirkel-badge:** blå sirkel med feit svart tekst, brukt til dato/USP
  ("Bli sertifisert fasilitator", "OSLO 19.–20. juni"). Signaturelement på SoMe-oppslag. Badgen står rett på
  ei flate. På skrå på eit foto er sirkelen eit klistremerke.
- **Layout:** smal tekstkolonne (`--breidd-tekst` 620px), tosplitta seksjonar (tekst venstre, bilete/sitat høgre),
  store luftrom mellom seksjonar, tynne svarte horisontale delelinjer.
- **Aksordion:** rader med tittel + chevron/pluss, skilde med tynne strekar.
- **Sitat:** store " -glyfar i svart, feit sitattekst, namn + tittel under; eller kursivt
  sitat i smal høgrekolonne.
- **Foto:** varme, uformelle foto av Are (kursleiar-situasjonar, portrett). Firkanta,
  aldri runda. På heltebilete: tittel på to kvite striper (`.tema-kvit`), eller hentetekst-boks i dei andre temaa.
- **Animasjon:** ingen — statiske sider.
- **Tredjeparts-embeds** (Spotify, YouTube, skjema) kan ikkje stylast og er eit godkjent
  unntak: dei behaldar eigne fargar og runde hjørne. Bygg aldri falske kopiar i brandfargar.
- **Mobilmeny:** under 600px kollapsar menyen til hamburger (≡ / ×) med full-breidd rader.
  Bruk **container queries** (`container-type:inline-size`) og ikkje media queries i
  designfilene — previewen skalerer sida, så media queries ser feil breidd.
- **Responsivt:** brekkpunkt 600/900/1200px, flytande type med `clamp()`, sidemarg
  `clamp(20px,5vw,48px)`, to-kolonne-seksjonar kollapsar med `auto-fit/minmax(min(320px,100%),1fr)`,
  trykkflater minst 48px, aldri vassrett skroll ved 320px. Sjå `tokens/responsiv.css`.
- **Logo:** ordmerket "Are Halland" er alltid ei lenke til forsida.
- **Ikonografi:** ingen ikonbibliotek. Unicode-teikn (chevron ∨, pluss +, stjerner ★,
  sitatteikn ") og tekst-smiley :-). Aldri emoji.

## IKONOGRAFI
Ingen ikonsystem. Brukte teikn: ▾/∨ og + i aksordion, ★ i rangeringar (gull/oransje #E8A33D),
store typografiske sitatteikn. Kjernemodell-elementa (trekant, kvadrat, sirkel, piler, vimplar)
fungerer som brand-grafikk — bygde som flate CSS-former, aldri som illustrasjonar med strek.

## Skrifter
Work Sans er sjølvhosta: woff2-filer i `fonts/` (latin-subset, dekkjer æøå) med `@font-face` i
`tokens/fonts.css`, og lisensen (SIL OFL 1.1) i `fonts/OFL-Work-Sans.txt`. Berre vektene 400, 600, 800
og kursiv 400 er med. Ingen kall til Google Fonts, så sidene lastar raskare og deler ikkje data med Google.

## Indeks
- `design.md` — **overordna designmal** (start her)
- `tokens.json` — alle tokens (fargar per flatetema, typografi, rom, radius); `tokens.css` blir generert frå han
- `components/bundle.js` og `components/bundle.css` — komponentane og grunnreglane deira
- `styles.css` — importerer `tokens/` for slides, malar og UI-kit (lenk denne éi fila der)
- `tokens/` — colors.css, typography.css, spacing.css, fonts.css, flater.css, klistremerke.css, responsiv.css
- `fonts/` — sjølvhosta Work Sans (woff2) og lisensen
- `guidelines/` — spesimen-kort (farger, typografi, former, striper og klistremerke, spacing, responsiv, sidemalar)
- `components/<Komponent>/` — README, typar og førehandsvising for Button, TextLink, CircleBadge,
  StarRating, Accordion, Quote, TestimonialCard, TextField, NewsletterForm, KursKort, BloggKort,
  Paginering, Innhaldsliste, SiteHeader, SiteFooter
- `components/core/`, `components/navigation/` — kjeldekoden (`.jsx`) til komponentane
- `assets/` — kjernemodell-grafikk (kjernemodell-elementer, core-sheet-farger,
  metode-diagrammer, element-veier-inn), bøker (bok-kjernemodellen, bok-engelsk-cover,
  bok-veske), portrett og foto (`foto-*.png`, are-portrett, forside-hero-original),
  kurs- og tenestebilete (kurs-masterclass, kurs-digitalt, teneste-ekspertevaluering),
  SoMe-malar (`some-*.png`)
- `referanse/` — skjermbilete av dagens nettstader, berre som referanse (ikkje assets)
  [`referanse/Referansekatalog.dc.html`](referanse/Referansekatalog.dc.html) — Referansekatalog – presentasjon (MAL 2025) og 51 referansebilete frå Google Drive, gruppert etter tema.
- `brief-nettstad-oppdatering.md` — feilliste og akseptkriterium for kjernekaren.no
- `brief-implementering-kjernekaren.md` — implementeringsbrief (rekkefølge, reglar, leveranse)
- `ui_kits/kjernemodellen/` — kursside (gul flate, nynorsk)
- `ui_kits/thecoremodel/` — bokside (rosa flate, engelsk)
- `templates/kursside/` — startpunkt: kurs-landingsside (gul flate, nynorsk)
- `templates/bokside/` — startpunkt: bok-landingsside (rosa flate, engelsk)
- `templates/bloggartikkel/` — startpunkt: fagartikkel (lys gul flate, innhaldsliste + nyheitsbrev)
- `templates/some-oppslag/` — startpunkt: SoMe-oppslag 1200×628 med sirkel-badge
- `templates/presentasjon/` — startpunkt: 16:9-presentasjon (7 slide-typar)
- `templates/rapport/` — startpunkt: lang rapport (`rapport.html`) og HTML-presentasjon (`presentasjon.html`) med drilldown frå slide til seksjon i rapporten
- `slides/` — enkeltslidar 1280×720; rapportslidane (funn, sitat, metode, tilrådingar, les heile rapporten, neste steg) deler `slides/rapport.css` og les berre token-variablar
- `templates/tale/` — startpunkt: talarpresentasjon i Are sin eigen stil (Urke-bilete med tittel på to kvite striper, kvite innhaldsslidar, lys grøne bodskapsslidar, skjermbilete med rund blå boble, blå avslutning). Slidetypane `slides/tale-*.html` deler `slides/tale.css`. Sjå design.md §8
- `ui_kits/kontekstarkitektur/` — kontekstarkitektur.no (blå flate): heim, metoden, kurs
- `*.dc.html` (rot) — arbeidsfiler frå kjelderepoet: flatetema-utforsking, rekonstruksjonar av
  dagens nettstader, hentetekst-alternativ, slidevariantar. Referanse, ikkje systemfiler.
- `thumbnail.html` — prosjektmerke (grøn flate + ordmerke + fargestripe)
- `assets/notes/SKILL.from-standalone.md` — inngang då systemet vart brukt som Agent Skill (eldre versjon)
- `github.md` — kjeldekopling og synk-logg mot aregh/designsystem

## Ryddingar i systemet (gjorde etter gjennomgang av kjernekaren.no)
- `--strek-svak` var `rgba(0,0,0,.45)`, som gir ulik strekfarge på kvar flate og bryt
  med "flatt og heilsvart". Er no alias for `--strek` (heilsvart).
- `--vekt-medium` (500) fjerna; `--vekt-feit` (700) peikar no på 800.
- `--tekst-h3` peikar på `--tekst-broedtekst`; kontrasten kjem frå vekt 800.
- `--farge-graa` flytta ut av kjernemodell-paletten til eigen "ikkje brandfargar"-seksjon,
  fordi grå ikkje har fargekoding og ikkje skal lesast som eit modell-element.
- `:focus-visible` er definert i `tokens/responsiv.css` (outline i `--fokusring`) — eit flatt, svart
  brand treng eksplisitt fokusmarkering.

## Medvitne tillegg
- `--stjerne: #E8A33D` — stjernefargen er sampla frå kursets stjernerangeringar,
  ikkje definert i manualen.
- Bakgrunnstintane #FEF2AE og #FEC4B2 er sampla frå nettsidene (ikkje i manualen).
