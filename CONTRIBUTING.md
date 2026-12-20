# Contributing to ARA 2724 — Habitat Guardian · Amphibians

Thank you for helping improve this local-first, trilingual (EN/PT/ES) habitat-guardian agent for amphibians.

## Principles
- **Local-first:** the page must work by opening `index.html` offline at a pond or stream. No trackers, remote fonts, analytics or required network calls; site records and evidence photos stay on the guardian's device until explicitly shared with landowners or authorities.
- **i18n parity:** every user-visible string in English must also exist in Portuguese and Spanish with comparable detail, so reports to neighbours, schools and councils carry the same facts in all three languages.
- **Habitat ethics:** content must never encourage moving frogs, tadpoles, water or plants between sites, handling animals without training and permits, or confronting people damaging habitat. Require boot and tool disinfection between water bodies (chytrid hygiene), landowner agreement for fencing or planting, and generalised locations for sensitive species.

## Making a change
1. Edit `index.html`, the READMEs, `docs/guide.md` or `examples/scenarios.md`, keeping the Habitat Guardian role specific: seasonal site visits, fixed photo points, threat logging, negotiated care actions.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; they verify required files, language parity markers and workflow contents.
3. Keep commits small and descriptive, one logical change per commit.
4. Open a pull request describing the change, languages updated and test output.

## Reporting issues
Include browser, language, steps to reproduce and whether the page was opened locally or via GitHub Pages. For habitat claims, give dates, season and evidence rather than anecdote.

## Português
Mantenha o princípio local-first, a paridade trilíngue EN/PT/ES e a ética de habitat (nunca mover animais, água ou plantas entre locais, desinfecção contra o quitrídio, acordo com proprietários, locais sensíveis generalizados, denúncia com evidências sem confronto). Execute `node tests/run.mjs` antes de enviar.

## Español
Mantén el principio local-first, la paridad trilingüe EN/PT/ES y la ética de hábitat (nunca mover animales, agua o plantas entre sitios, desinfección contra el quitridio, acuerdo con propietarios, lugares sensibles generalizados, denuncia con evidencias sin confrontación). Ejecuta `node tests/run.mjs` antes de enviar.
