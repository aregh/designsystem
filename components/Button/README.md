Flat knapp med svart tekst, brukt til alle CTA-ar ("Gå til påmelding", "Hald meg oppdatert!"). Temaet avgjer korleis han ser ut:

- `kvit` (ny kjernekaren.no, tilbod og lysark, Are 22.12.2026): lilla vimpel (#E6B0F9)
- `lys-gul`, `groenn`, `gul`, `blaa`: laksefarga rektangel (#FD9F78)
- `rosa`: svart med kvit tekst

Same form og same ord for same handling overalt. Spissen på vimpelen er fast (1.6em), så teksten blir ikkje kutta på lange knappar. Ved tastaturfokus snur vimpelen fargane, for forma klipper bort ein ring.

\`\`\`jsx
<Button href="#pamelding">Gå til påmelding</Button>
<Button caps>Buy the book now</Button>
\`\`\`

Det finst ingen sekundær- eller ghost-variant i brandet; sekundærhandlingar er understreka tekstlenker (TextLink).
