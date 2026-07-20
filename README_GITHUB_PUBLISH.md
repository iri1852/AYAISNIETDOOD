Publicatie naar GitHub Pages — snelle handleiding

Volg deze stappen nadat je een gratis GitHub-account hebt aangemaakt.

Stap A — Maak een nieuwe repository op GitHub
1. Ga naar https://github.com en log in.
2. Klik op "New repository".
3. Vul een naam in, bijvoorbeeld: troost-voor-<naam>
4. Zet de repository op Public (gratis) en laat "Initialize this repository with a README" uitgevinkt.
5. Maak de repository aan.

Stap B — Upload de site vanaf je computer (kopieer en plak deze commando's in je terminal)
1. Download of zet de bestanden van deze map (index.html en README_GITHUB_PUBLISH.md) in één lokale map, bijvoorbeeld ~/troost-site
2. Open terminal en ga naar die map:

   cd ~/troost-site

3. Voer de volgende git-commando's uit (vervang <USERNAME> en <REPO>):

   git init
   git checkout -b main
   git add .
   git commit -m "Initial site: troost voor vriendin"
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git push -u origin main

Opmerking: bij het pushen wordt je gevraagd om in te loggen (gebruik je GitHub gebruikersnaam en wachtwoord of een persoonlijke access token als GitHub dat vereist).

Stap C — Zet GitHub Pages live
1. Ga naar je repository op GitHub (https://github.com/<USERNAME>/<REPO>/settings/pages)
2. Onder "Build and deployment" kies "Branch: main" en folder "/ (root)". Sla op.
3. Na enkele minuten is de site bereikbaar via: https://<USERNAME>.github.io/<REPO>/

Extra tips
- Als je wilt dat de site op https://<USERNAME>.github.io/ (zonder extra pad) staat, kun je de repository naam op <USERNAME>.github.io zetten; dat vervangt de gewone regels.
- Als je hulp wilt bij de exacte commandoregelstappen, zeg dan welke OS je gebruikt (Windows/Mac/Linux) en ik geef stap-voor-stap commando's.

Privacy & notities
- GitHub Pages is gratis en levert HTTPS. De site is openbaar.
- Als je liever privé wilt houden, zijn er andere opties (maar die vereisen meestal een account of betaalde dienst).

---
Bestanden in deze map:
- index.html  (statistische one-page site met meerdere voorbeeldteksten)
- README_GITHUB_PUBLISH.md (dit bestand)
- .nojekyll  (optioneel, voorkomt dat GitHub Pages Jekyll probeert te verwerken)
