# pieter-vandenkeybus.eu

Derde variant van de persoonlijke site van Pieter Van den Keybus — UX- & CX-consultant uit Antwerpen.
Andere insteek dan de twee andere domeinen: deze pagina draait om **werkwijze en aanpak** (Over / Aanpak / Domeinen / Achtergrond / Contact).
Statische single-page site (HTML/CSS), te deployen via GitHub Pages of Vercel.

## Bestanden
- `index.html` — de volledige pagina (inline CSS, geen build nodig)
- `robots.txt` — verwijst naar de sitemap
- `sitemap.xml` — één URL (homepage), hreflang nl-BE

## Deploy
**GitHub Pages:** repo → Settings → Pages → branch `main`, map `/root`. Custom domain `pieter-vandenkeybus.eu` instellen, "Enforce HTTPS" aanzetten.
**Vercel:** import repo → framework "Other" → custom domain toevoegen.

## SEO-checklist na deploy
1. Domein koppelen en HTTPS forceren.
2. Property aanmaken in Google Search Console voor `pieter-vandenkeybus.eu`.
3. `sitemap.xml` indienen in Search Console.
4. `lastmod` updaten bij elke inhoudelijke wijziging.

## Hoe deze versie onderscheidend is van de andere twee
- **Andere structuur:** Over / Aanpak (4-stappen-tijdslijn) / Domeinen / Achtergrond / Contact, i.p.v. een klassieke diensten-opsomming.
- **Andere copy:** volledig herschreven, met focus op werkwijze i.p.v. een profiel- of dienstenpagina.
- **Ander visueel ontwerp:** violet/plum-palet met Spectral + Space Grotesk (de andere sites gebruiken blauw resp. groen, met andere fonts).
- **Eigen canonical** (`https://pieter-vandenkeybus.eu/`) en eigen schema `@id`'s op het `.eu`-domein.
- **`sameAs`** linkt nu alle drie de domeinen + LinkedIn + Uflow, zodat Google ze als één persoon ziet.

## Belangrijk: maak de koppeling wederzijds
Voeg op de twee andere sites `https://pieter-vandenkeybus.eu` toe aan hun `sameAs`-lijst in het Person-schema.
Zo verwijzen alle drie de domeinen naar elkaar en is er geen twijfel dat het om dezelfde persoon gaat.

Drie NL-sites voor dezelfde persoon concurreren vooral voor je eigen naam. Deze .eu-versie heeft
bewust een eigen invalshoek (werkwijze) zodat ze ook voor andere zoekopdrachten kan ranken.
