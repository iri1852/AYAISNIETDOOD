# Website: Troosten van een vriendin — Requirements

Datum: 2026-07-20

Doel
------
Een eenvoudige, liefdevolle en toegankelijke one-page website die bedoeld is om een vriendin te troosten die een keelontsteking heeft. De website moet volledig gratis gehost worden en door mij (de AI-assistent) volledig ingericht kunnen worden zonder dat jij accounts hoeft aan te maken.

Randvoorwaarden
--------------
- Alle onderdelen en hosting moeten gratis zijn.
- Jij (de gebruiker) hoeft geen accounts aan te maken of credentials te geven.
- De assistant moet in staat zijn om alle stappen zelfstandig uit te voeren binnen de beschikbare tooling en netwerkmogelijkheden.
- Content (tekst, foto of audio) moet beschikbaar of aangeleverd worden door de gebruiker wanneer privé of persoonlijk materiaal vereist is.

Functionele eisen
-----------------
1. One-page statische website (HTML/CSS, evt. kleine JS) met:
   - Hoofdtitel en persoonlijke boodschap(s)
   - Foto(’s) of illustratie(s) (optioneel)
   - Een korte getimede boodschap of animatie (optioneel)
   - Knop om de pagina als PDF te downloaden/printen (optioneel)
   - Mobielvriendelijk (responsive)
2. Eenvoudig ontwerp, leesbaar, toegankelijk (contrasten, alt-tekst voor afbeeldingen).
3. HTTPS-toegang indien hosting dit ondersteunt.
4. Duidelijke melding van privacy (geen tracking, geen opslag van bezoekersgegevens).

Niet-functionele eisen
----------------------
- Laadtijd laag (kleine assets, geoptimaliseerde afbeeldingen).
- Minimale onderhoudsbehoefte.
- Zo veel mogelijk open-source/licentievrije assets (afbeeldingen, fonts).

Inhoud & assets
---------------
- Tekst: korte troostende boodschap (in het Nederlands). Als je wilt kan ik voorbeelden aanmaken, maar persoonlijke details kun je aanleveren.
- Afbeelding(en): optioneel. Als je geen eigen foto wilt gebruiken, gebruik ik rechtenvrije illustraties/stock (gratis).
- Eventuele audio (bijv. kort ingesproken boodschap) — optioneel, liefst door jou aangeleverd als je dat wilt.

Privacy & juridische aandachtspunten
-----------------------------------
- Geen tracking, geen analytics.
- Afbeeldingen van personen: controleer of je toestemming hebt om te publiceren. Als de pagina privé of tijdelijk moet blijven, geef dat aan.

Technische aanpak (mogelijkheden en beperkingen)
-----------------------------------------------
- Type site: statische HTML/CSS (optioneel kleine JS). Dit is eenvoudig, snel en werkt op vrijwel alle gratis hosts.
- Hosting-opties zonder jouw account:
  - Anonieme hosting/bestandssharing (bijv. transfer.sh, 0x0.st, of soortgelijke diensten) via upload. Voordeel: geen account nodig. Nadeel: bestanden kunnen tijdelijk of minder geschikt voor lange termijn hosting zijn en geen HTTPS-certificaat garantie op alle diensten.
  - Publiceer een statische site als een enkele HTML-bestand geüpload naar een gratis bestandshost en deelbare URL. Dit voldoet aan "geen account" maar is mogelijk tijdelijk.
- Hosting-opties die doorgaans wél een account vereisen (maar meer permanent): GitHub Pages, Netlify, Vercel, Cloudflare Pages. Deze bieden gratis HTTPS en permanente hosting, maar vragen een (gratis) account of een repository op GitHub.

Deliverables
------------
- Volledige statische site (HTML/CSS/JS en assets) in de projectmap.
- Één permanente of tijdelijke URL waar de site bereikbaar is (afhankelijk van hostingkeuze).
- Uitleg (kort) over hoe de site verder te updaten of hoe jij zelf (indien gewenst) later een account kunt aanmaken voor permanente hosting.

Tijdslijn (voorstel)
---------------------
1. Specficatie afronden: antwoorden op onderstaande vragen (dit document bevat de vragen).
2. Assistant genereert de site (HTML/CSS), inclusief één of meer voorgestelde teksten/ontwerpen.
3. Assistant host de bestanden op de gekozen gratis/anon service en levert de URL.
4. Kleine correctieronde indien nodig (tekst, kleur, afbeelding).

Vragen en onzekerheden (antwoord nodig voordat verdergegaan wordt)
------------------------------------------------------------------
1. Tekstinhoud: wil je een persoonlijke tekst schrijven of wil je dat ik meerdere voorbeeldteksten maak waaruit je kiest? (vermeld eventueel toon: liefdevol, speels, serieus)
2. Afbeeldingen: heb je eigen foto('s) die je wilt gebruiken? Zo ja: uploaden of aangeven hoe ik ze krijg. Zo niet: akkoord met rechtenvrije illustraties?
3. Privacystatus: mag de pagina publiekelijk vindbaar zijn of wil je een tijdelijke/privé-link (minder kans op lange termijn beschikbaarheid)?
4. Hosting-voorkeur: geef je de voorkeur aan 100% anoniem/tijdelijk (geen accounts, mogelijk minder permanent) of aan permanente gratis hosting (zoals GitHub Pages) waarvoor normaal gesproken een account nodig is? (Als je strikt geen account wilt, kies anoniem)
5. Interactiviteit: wil je dat bezoekers iets kunnen achterlaten (bv. gastboek/bericht)? Dat vereist opslag/third-party services en/of een eenvoudige backend — dit kan moeilijk zijn zonder een account of betaalde service.
6. Domeinnaam: wil je een eigen domein (vereist aankoop of DNS-mapping) of is een gratis gedeelde URL prima?
7. Design-voorkeuren: kleurenschema, lettertype, eventuele voorbeelden van websites die je mooi vindt?
8. Taal: Nederlands (standaard) of ook Engelse vertaling?
9. Toegankelijkheid: speciale eisen (grote letters, dyslexie-vriendelijke lettertypes)?
10. Deadline/urgentie: wanneer moet het live staan?

Opmerkingen over beperkingen en wat ik zelfstandig kan doen
-----------------------------------------------------------
- Ik kan binnen deze omgeving de statische site genereren (HTML/CSS/JS) en optimaliseren.
- Ik kan bestanden uploaden naar bepaalde anonieme file-hosting services via HTTP (indien netwerktoegang beschikbaar). Deze leveren doorgaans een directe URL.
- Ik kan geen externe account aanmaken namens jou op diensten waarvoor echte gebruikersaccounts nodig zijn (en dat wil je ook niet). Voor permanente, managed hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages) is een gratis account meestal nodig.
- Als anonieme hosting acceptabel is, kan ik de site direct publiceren en de link hier delen zonder dat jij iets hoeft te doen.

Volgende stap
-------------
Beantwoord (minimaal) vraag 1 (tekst) en vraag 4 (hosting-voorkeur). Als je wilt dat ik direct verderga met een voorgestelde standaardtekst en anonieme hosting (aanbevolen voor geen-account-vereiste), geef dan "Ga door: anonieme hosting en maak standaardtekst".



---
(Deze file is gemaakt om een complete en reproduceerbare workflow mogelijk te maken. Antwoord op de vragen hierboven zodat ik direct kan beginnen met genereren en publiceren.)
