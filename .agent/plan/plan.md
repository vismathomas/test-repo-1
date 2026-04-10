# Implementation Plan: Test repo

**Issue:** ABSC-123
**Repository:** https://github.com/vismathomas/test-repo-1
**Branch:** main
**Dato:** 2026-04-10
**Versjon:** 2.0

---

## 1. Problembeskrivelse

Den nåværende statiske nettsiden (`index.html`) bruker et nøytralt blå-grått fargetema (`#f0f4f8` bakgrunn, `#333`/`#555` tekst). Oppgaven er å endre fargepaletten til et **oransje og blågrønt (teal)** fargeskjema for å gi siden en mer visuell identitet. I tillegg, basert på tilbakemelding fra interessenter, skal det legges til et **tilfeldig bilde fra Unsplash**, sentrert over teksten, for å gjøre siden mer visuelt tiltalende.

Nåværende tilstand:
- Bakgrunnsfarge: `#f0f4f8` (lys blågrå) — linje 15
- Tekstfarge: `#333` (mørk grå) — linje 16
- Avsnittsfarge: `#555` (middels grå) — linje 29
- Ingen bilder på siden

## 2. Rotårsaksanalyse

Dette er ikke en feilretting, men en visuell designendring. Den nåværende koden i `index.html` (linje 7–31) definerer alle stiler inline i en `<style>`-blokk. Fargeverdiene er hardkodet som HEX-verdier:

- **Linje 15:** `background-color: #f0f4f8;` — nøytral bakgrunn uten merkevarefarger
- **Linje 16:** `color: #333;` — generisk mørk tekstfarge
- **Linje 29:** `color: #555;` — generisk avsnittsfarge

Det finnes ingen `<img>`-element i `<body>` (linje 32–38), så det er ingen visuell illustrasjon på siden. Strukturen i `<main>` (linje 33–36) inneholder kun en `<h1>` og en `<p>`.

## 3. Foreslått løsning

Løsningen innebærer to endringer i `index.html`:

1. **Fargeendring:** Erstatte de eksisterende nøytrale fargene med et oransje-og-teal fargeskjema:
   - Bakgrunn: teal-basert farge (f.eks. `#e0f2f1` eller lignende lys teal)
   - Overskrift (`h1`): oransje farge (f.eks. `#FF6F00` eller `#E65100`)
   - Brødtekst (`p`): mørk teal (f.eks. `#00695C`)
   - Valgfritt: aksenter eller gradienter som kombinerer oransje og teal

2. **Unsplash-bilde:** Legge til et `<img>`-element som bruker Unsplash Source API (`https://source.unsplash.com/random/800x400`) sentrert over teksten i `<main>`-blokken, med passende CSS for sentrering og responsivitet.

Designbeslutninger:
- Inline CSS beholdes (ingen ekstern stylesheet) for å holde det konsistent med eksisterende arkitektur
- Unsplash Source API brukes for enkelhet — ingen API-nøkkel nødvendig
- Bildet begrenses i bredde med `max-width` for responsivitet

## 4. Implementeringsoppgaver

### Gruppe 1: Fargeendring

| # | Oppgave | Type | Fil(er) |
|---|---------|------|---------|
| 1 | Endre `background-color` fra `#f0f4f8` til en lys teal-farge (f.eks. `#e0f2f1`) på `body` | TASK | `index.html` (linje 15) |
| 2 | Endre `color` på `body` fra `#333` til en mørk teal-farge (f.eks. `#004D40`) | TASK | `index.html` (linje 16) |
| 3 | Endre `color` på `h1` til oransje (f.eks. `#E65100`) ved å legge til en `color`-egenskap i `h1`-regelen | TASK | `index.html` (linje 23–26) |
| 4 | Endre `color` på `p` fra `#555` til mørk teal (f.eks. `#00695C`) | TASK | `index.html` (linje 29) |

### Gruppe 2: Unsplash-bilde

| # | Oppgave | Type | Fil(er) |
|---|---------|------|---------|
| 1 | Legg til CSS-stil for bildet (`.hero-image`) med `display: block`, `margin: 0 auto 1.5rem`, `max-width: 100%`, `border-radius` og `height: auto` | TASK | `index.html` (stil-blokken, linje 7–31) |
| 2 | Legg til `<img>`-element med `src="https://source.unsplash.com/random/800x400"`, `alt`-tekst og `class="hero-image"` som første element i `<main>`, over `<h1>` | TASK | `index.html` (linje 34, før `<h1>`) |

## 5. Berørte filer

| Fil | Endringstype | Formål |
|-----|-------------|--------|
| `index.html` | Endre | Oppdatere fargeverdier i CSS og legge til Unsplash-bilde |

## 6. Testing og validering

- **Visuell inspeksjon:** Åpne `index.html` i en nettleser og verifiser at:
  - Bakgrunnen har en lys teal-tone
  - Overskriften vises i oransje
  - Brødteksten vises i mørk teal
  - Et tilfeldig bilde fra Unsplash vises sentrert over teksten
- **Responsivitet:** Sjekk at bildet skalerer riktig på ulike skjermstørrelser (mobil, nettbrett, desktop)
- **Nettleserkompatibilitet:** Test i Chrome, Firefox og Safari for konsistent rendering
- **Bildeinnlasting:** Verifiser at Unsplash-bildet lastes inn korrekt, og at siden ser akseptabel ut selv om bildet ikke lastes (legg til `alt`-tekst)

## 7. Risiko og tilbakerulling

| Risiko | Sannsynlighet | Tiltak |
|--------|--------------|--------|
| Unsplash Source API kan bli utilgjengelig eller endre URL-struktur | Lav | Bruke `alt`-tekst som fallback; vurdere å lagre et standardbilde lokalt |
| Fargevalg kan ha dårlig kontrast/tilgjengelighet | Lav | Sjekke fargekontrast med WCAG-verktøy før ferdigstillelse |
| Unsplash-bilde kan ha upassende innhold | Svært lav | Vurdere å bruke en spesifikk Unsplash-samling eller søkeord for å filtrere |

**Tilbakerullingsstrategi:** Siden dette kun er endringer i én fil (`index.html`), kan endringen enkelt reverters med `git revert` på den aktuelle commit-en.

## 8. Åpne spørsmål

1. **Eksakte fargeverdier:** Er det spesifikke HEX/RGB-verdier for oransje og teal som skal brukes, eller kan utvikleren velge passende nyanser?
2. **Unsplash-søkeord:** Skal bildet filtreres etter et bestemt tema (f.eks. natur, teknologi), eller er et helt tilfeldig bilde akseptabelt?
3. **Unsplash API-metode:** `source.unsplash.com` er enklest men gir et nytt bilde ved hver sideinnlasting. Er dette ønsket oppførsel, eller skal bildet være fast?

```yaml-questions
- question: "Er det spesifikke HEX/RGB-fargeverdier for oransje og teal som skal brukes?"
  context: "Uten definerte merkevarefarger vil utvikleren velge nyanser basert på estetikk og tilgjengelighet."
- question: "Skal Unsplash-bildet filtreres etter et bestemt tema eller søkeord?"
  context: "Et helt tilfeldig bilde kan vise upassende eller irrelevant innhold."
- question: "Skal bildet fra Unsplash endres ved hver sideinnlasting, eller skal det være det samme bildet?"
  context: "source.unsplash.com gir et nytt bilde ved hver lasting, noe som kan være uønsket."
```