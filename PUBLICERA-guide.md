# Soldatsjukvård Fältstöd – så publicerar du appen

Appen är nu PWA-redo. Här är stegen från din dator till Google Play.

## Filerna du har fått

Lägg ALLA dessa filer i samma mapp:

- `index.html` – själva appen (samma som tccc-cmc-trainer.html, men rätt namn för PWA)
- `manifest.json` – appens namn, ikon och färger
- `service-worker.js` – gör appen installerbar och offline
- `icon-192.png`, `icon-512.png` – app-ikoner
- `icon-maskable-192.png`, `icon-maskable-512.png` – ikoner för Android
- `icon-180.png`, `favicon-64.png` – för iOS/webbläsare
- `privacy-policy.html` – integritetspolicy (Google Play kräver den)

(Du behöver inte `tccc-cmc-trainer.html` längre – `index.html` är kopian som används.)

## Steg 1 – Lägg appen på webben (gratis)

PWA måste ligga på en https-adress. Välj en:

- **Netlify** (enklast): gå till netlify.com, dra hela mappen till "deploy"-rutan. Klart på en minut.
- **Cloudflare Pages** eller **GitHub Pages** fungerar också.

Du får en adress typ `https://soldatsjukvard.netlify.app`. Öppna den i mobilen och testa att "Lägg till på hemskärmen" fungerar och att appen funkar offline (slå på flygplansläge och öppna den).

Lägg även upp `privacy-policy.html` – du får en adress till den, den behövs i steg 3.

## Steg 2 – Paketera för Google Play

Använd **PWABuilder** (gratis, ingen Mac behövs):

1. Gå till pwabuilder.com
2. Klistra in din https-adress från steg 1
3. Klicka "Package for stores" → Android
4. Ladda ner `.aab`-filen (det är den Google Play vill ha)

Alternativ: verktyget **Bubblewrap** via kommandoraden gör samma sak.

## Steg 3 – Google Play Console

1. Skapa konto på play.google.com/console (25 USD engångsavgift)
2. Sätt upp betalningsprofil (kopplat till bankkonto) om du vill ta betalt
3. Skapa en ny app, fyll i:
   - Namn: **Soldatsjukvård Fältstöd**
   - Beskrivning (se förslag nedan)
   - Ikon: `icon-512.png`
   - Länk till integritetspolicy (adressen från steg 1)
   - Innehållsklassificering (fyll i formuläret)
4. Ladda upp `.aab`-filen
5. För betald app: sätt pris under "Priser"
6. Skicka för granskning

## Förslag på butiksbeskrivning

**Kort:**
Fältstöd och repetitionsverktyg för taktisk stridssjukvård (TCCC). Fungerar offline.

**Lång:**
Soldatsjukvård Fältstöd är ett snabbt referens- och repetitionsverktyg för taktisk stridssjukvård, byggt för personal som övar sällan. Innehåller MARCH-PAWS och CABcDE med fasindelning (CUF/TFC/TACEVAC), färdiga scenarion, skillstationer, läkemedelsdoser och egna fickminnen. Fungerar helt offline.

OBS: Appen är ett träningsverktyg, inte en auktoritativ medicinsk källa. Gällande doktrin och medicinskt ansvarig gäller alltid före appen.

## Innan du publicerar – viktigt

- **Fyll i [DATUM] och [DIN E-POSTADRESS] i privacy-policy.html**
- **Låt en medicinskt ansvarig granska innehållet** innan bredare spridning
- Testa appen på en riktig telefon: alla flikar, sök, textstorlek, fickminnen, scenarion
- För en medicinapp kan Google ställa extra frågor – ha ansvarsfriskrivningen redo

## Uppdatera appen senare

När du vill ändra något: uppdatera `index.html` på din hosting, öka versionsnumret i `service-worker.js` (t.ex. `soldatsjv-v1` → `soldatsjv-v2`), och kör PWABuilder igen för en ny `.aab`.
