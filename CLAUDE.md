# Projekt-Kontext: Bodega Andalucía

> **Stand:** 2026-05-03 · **Phase:** Design-Auswahl (zwei Mockups live, warten auf Kunden-Feedback)

## Kunde

**Bodega Andalucía** — spanisches Tapas-Restaurant in Hanau-Steinheim.

| Feld | Wert |
|---|---|
| Adresse | Platz des Friedens 3, 63456 Hanau (Steinheim) |
| Telefon | 06181 503 12 21 |
| E-Mail | info@bodega-andalucia.de |
| Instagram | [@bodegaandalucia](https://www.instagram.com/bodegaandalucia) |
| Inhaber (laut Insta) | Murat Kocaslan |
| Google Maps | [Bodega Andalucía Hanau](https://maps.app.goo.gl/fzW2pdTSnzEpqYjY8) |
| Bestands-Web | nur generischer geo.io-Eintrag, soll abgelöst werden |
| USP | spanisch · authentisch · frauengeführt · einladend |
| Küche | Tapas, Paella valenciana, Pulpo, Tortilla, Vinos (Rioja, Jerez) |

## Aktueller Stand

**Was existiert:**
- Zwei statische HTML-Mockups als Single-File-Seiten (kein Build-Step nötig)
- GitHub-Repo `EnisC-Fortiscloud/bodega-andalucia-mockups` (public)
- GitHub Pages aktiv und live

**Live-URLs (Kunden-Vorschau):**
- Auswahlseite: https://enisc-fortiscloud.github.io/bodega-andalucia-mockups/
- Variante A · Tinta y Sol (hell): https://enisc-fortiscloud.github.io/bodega-andalucia-mockups/light-tinta-y-sol/
- Variante B · Bodega Nocturna (dunkel): https://enisc-fortiscloud.github.io/bodega-andalucia-mockups/dark-bodega-nocturna/

**Repo:** https://github.com/EnisC-Fortiscloud/bodega-andalucia-mockups
**Pages-Rebuild:** automatisch bei jedem Push auf `main` (~1–2 min)

## Repo-Struktur

```
mockups/
├── CLAUDE.md                        ← du liest sie gerade
├── README.md                        ← Kunden-orientierte Übersicht
├── .gitignore
├── index.html                       ← Auswahlseite (vergleicht beide Varianten)
├── light-tinta-y-sol/index.html     ← Variante A
└── dark-bodega-nocturna/index.html  ← Variante B
```

## Design-Direktionen (Mockups)

### Variante A · "Tinta y Sol" (hell, warm, editorial)
- Palette: Cremepapier `#F4EAD2` · Terracotta `#B84526` · Olive `#56612F` · Saffran `#E2A33B`
- Typo: **Fraunces** (Display, italic-stark) + **Inria Sans** (Body)
- Stimmung: lichter Vormittag in Sevilla, freundlich, familiär
- Decorative: Papier-Grain-Overlay (SVG-Noise), runder Saffran-Stempel "Hecho con amor"

### Variante B · "Bodega Nocturna" (dunkel, cinematisch)
- Palette: Charcoal `#0C0907` · Bone `#EFE6D8` · Saffran `#D89A2C` · Wein `#7A1E22`
- Typo: **Cormorant Garamond** italic (Display) + **Plus Jakarta Sans** (Body) + **JetBrains Mono** (Preise/Mono-Akzente)
- Stimmung: später Abend bei Kerzenlicht, wine-bar, intim
- Decorative: Film-Grain · Saffran-Glow in Ecken · Hairline-Borders auf Fotos

**Beide:** identische Inhalts-Struktur (Hero · USP-Marquee · Story · Karte mit 6 Tapas · Galerie · Reservierung · Footer), Scroll-Reveal-Animationen via IntersectionObserver, Unsplash-Platzhalterbilder, Mobile-First-CSS.

## Offene Entscheidungen

1. **Design-Richtung:** Kunde muss A oder B wählen (oder Hybrid signalisieren)
2. **Domain:** Status von `bodega-andalucia.de` ungeklärt — wem gehört sie?
3. **Reservierungs-Tool:** zunächst nur Telefon/Mail oder gleich Quandoo/OpenTable einbinden?
4. **Karten-Embed:** Google Maps mit Cookie-Consent vs. Leaflet/OSM (DSGVO-freundlicher)

## Geplanter Tech-Stack (für Produktivseite)

- **Framework:** Astro + Tailwind CSS (statisch, schnell, top SEO, i18n-fähig)
- **Sprachen:** DE primär, EN als Toggle
- **Hosting:** Cloudflare Pages oder Netlify (free, SSL inklusive)
- **Analytics:** Plausible (cookieless, DSGVO)
- **Formular:** Web3Forms / Formspree → info@bodega-andalucia.de
- **Karte:** wahrscheinlich Leaflet + OSM (siehe offene Frage 4)
- **Schema.org:** `Restaurant` mit `servesCuisine: Spanish`, `openingHours`, `geo`, `aggregateRating`
- **Pflicht (DE):** Impressum §5 TMG, DSGVO-Datenschutz, LMIV-Allergenkennzeichnung

## Was vom Kunden noch fehlt

- Logo + Markenfarben (falls existent)
- Eigene Fotos (Lokal innen/außen, Speisen, Team) — Unsplash-Platzhalter müssen ersetzt werden, ggf. Profi-Shooting empfehlen
- Aktuelle Speisekarte (PDF/Word)
- Genaue Öffnungszeiten + Ruhetag + Feiertagsregeln *(Mockup nutzt aktuell "Di–So 17:00–23:00, Mo Ruhetag" als Annahme)*
- Inhaberdaten fürs Impressum
- Storytext (Gründungsjahr, Geschichte hinter "frauengeführt")

## Workflow / Tooling

- **GitHub-Auth:** `gh` CLI als `EnisC-Fortiscloud` eingeloggt (Token-Scopes: `repo`, `read:org`, `gist`)
- **Push:** `git push origin main` aus `mockups/`-Ordner — Pages baut ~1 min
- **Pages-Status prüfen:** `gh api /repos/EnisC-Fortiscloud/bodega-andalucia-mockups/pages --jq .status`
- **Frontend-Design-Skill:** in `~/.claude/settings.json` als `enabledPlugins` aktiviert (`frontend-design@claude-plugins-official`) — wird nach Claude-Code-Neustart geladen
- **Working-Dir-Hinweis:** Repo liegt unter Google Drive (`Website Project/mockups/`) — git funktioniert, aber `.DS_Store` etc. via `.gitignore` rausgehalten

## Nächste Schritte (nach Kunden-Feedback)

1. Gewählte Design-Variante in `bodega-andalucia/` (neuer Schwester-Ordner zu `aymati/`, `gala-bau/` etc.) als Astro-Projekt initialisieren
2. Inhalte mit echten Daten füllen (Karte, Bilder, Texte)
3. Domain klären, DNS-Cutover planen
4. Google Business Profile beanspruchen/optimieren (paralleler Local-SEO-Track)
5. Mockup-Repo bleibt als History/Referenz bestehen oder wird archiviert

## Wichtige Hinweise für künftige Sessions

- Restaurant ist **frauengeführt** — bei Texten und Bildauswahl im Kopf behalten
- Standort **Hanau-Steinheim** bei Local-SEO immer mitführen (nicht nur "Hanau")
- Mockup-Inhalte (Preise, Speisen, Texte) sind **Beispiel-Daten** — nicht für Produktiv übernehmen ohne Kunden-Abnahme
- Bilder sind **Unsplash-Platzhalter** — vor Produktiv-Launch durch eigene Aufnahmen ersetzen
