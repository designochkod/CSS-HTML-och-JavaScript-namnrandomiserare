# Klass och ID randomiserare för CSS-, HTML- och JavaScript
Ett fristående webbaserat verktyg som byter ut klassnamn och ID:n i CSS-, HTML- och JavaScript-filer mot slumpmässiga värden. Samma ursprungliga namn får samma nya namn i alla filer.

![Beskrivning av bilden](klassidbyte1.png)
![Beskrivning av bilden](klassidbyte2.png)
![Beskrivning av bilden](klassidbyte3.png)
![Beskrivning av bilden](klassidbyte4.png)

Använder följande:
`https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js`
`https://esm.sh/postcss@8.5.6`
`https://esm.sh/postcss-selector-parser@7.1.0`
`https://esm.sh/@babel/parser@7.27.5`

## Funktioner

- Läser in CSS, HTML och JavaScript.
- Samlar klassnamn och ID:n från CSS-selektorer och HTML-attribut.
- Uppdaterar stödda statiska JavaScript-referenser till DOM-element.
- Genererar unika namn med valbar längd från 1 till 64 tecken.
- Låter dig välja en eller flera teckenuppsättningar:
  - Gemener: `a–z`
  - Versaler: `A–Z`
  - Siffror: `0–9`
- Visar en mappning mellan gamla och nya namn.
- Låter dig kopiera resultaten eller ladda ned dem som en ZIP-fil.

## Varför inte bara använda regex?

Regex kan fungera för enkla, väl avgränsade fall. Det kan till exempel räcka för att ersätta ett känt klassnamn i en liten CSS-fil med ett förutsägbart format. Problemet är att CSS, HTML och JavaScript har olika syntax och innehåller sammanhang där samma tecken betyder olika saker.

En generell sök-och-ersätt-regel kan därför råka ändra sådant som inte är ett klassnamn eller ID. I CSS kan exempelvis `#` inleda ett ID i en selektor, men också ingå i en hex-färg i en deklaration. I JavaScript kan en sträng innehålla en selektor, vanlig text eller något som bara liknar en referens. Att skilja dessa fall åt kräver mer än att hitta ett visst textmönster.

Regex kan också få svårt att hantera variationer i syntax, escape-tecken, citattecken och nästlade strukturer. Det går att lägga till fler regler för varje särskilt fall, men reglerna blir lätt sköra: de kan missa giltig syntax eller påverka innehåll som inte ska ändras. Det betyder inte att regex aldrig kan användas, utan att det inte är ett tillförlitligt generellt sätt att bearbeta dessa språk strukturellt.

Verktyget använder därför parsers för att identifiera relevanta delar av koden innan namn byts. Det minskar risken för oavsiktliga ändringar, men garanterar inte att varje specialfall eller dynamisk kod kan hanteras automatiskt.

## Varför används externa bibliotek?

Webbläsaren har en inbyggd `DOMParser` för HTML, så HTML-parsningen behöver inget externt bibliotek. För CSS och JavaScript används externa bibliotek eftersom webbläsaren inte erbjuder motsvarande inbyggda, generella parsers för att på ett tillförlitligt sätt analysera och ändra dessa språk.

- **PostCSS** läser och skriver om CSS-strukturen.
- **postcss-selector-parser** tolkar CSS-selektorer, så att namn kan ändras i selektorer utan att deklarationer som färger påverkas.
- **@babel/parser** analyserar JavaScript-syntax och hjälper verktyget att hitta stödda statiska DOM-referenser i stället för att söka igenom all text.
- **JSZip** skapar en ZIP-fil med resultaten.

Biblioteken tar hand om språkens syntax och struktur som annars skulle behöva hanteras med egna, omfattande regler. De laddas från externa CDN:er via ES-moduler, vilket innebär att en internetanslutning kan krävas när verktyget öppnas.

## Kom igång

1. Spara verktygets kod som en HTML-fil, till exempel `index.html`.
2. Öppna filen i en modern webbläsare.
3. Ange eller klistra in CSS-, HTML- och JavaScript-innehåll.
4. Välj önskad namnlängd och teckenuppsättningar.
5. Kör namnbytet och granska resultatet och mappningen.
6. Kopiera resultaten eller ladda ned ZIP-filen.

## JavaScript-begränsningar

Verktyget uppdaterar statiska strängreferenser i stödda DOM-anrop, till exempel `getElementById`, `querySelector` och `classList`.

Dynamiskt konstruerade klassnamn och ID:n kan inte alltid identifieras säkert. Namn som byggs med variabler, strängsammanslagning eller annan körningslogik kan behöva granskas och uppdateras manuellt. Granska resultaten och testa webbplatsen efter namnbytet, särskilt om projektet använder dynamiska selektorer eller JavaScript-mönster som verktyget inte stöder.
