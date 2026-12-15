# Fysikalisk äggtimer

En äggtimer för mobilen som räknar ut koktiden med en fysikalisk modell när äggen läggs i **kallt vatten** och plattan slås på samtidigt.

**Öppna appen:** https://olleviotti.github.io/fysikalisk-aggtimer/

På iPhone: öppna länken i Safari → Dela → *Lägg till på hemskärmen*.

## Så används den

Första gången visar appen en kort guide med en ruta i taget som förklarar ägget, grafen, kokgraden, uppvärmningen, storlek och antal samt …-knappen. Den kan hoppas över och visas igen från inställningarna.

Appen har en enda skärm. Längst ner finns alltid kokgrad, uppvärmning, storlek och antal ägg. Ovanför visar grafen och äggets tvärsnitt förloppet, med timern i ägget. Ägget är också knappen: texten i gulan visar vad ett tryck gör (*Start*, *Det kokar*, *Stopp*, *Stäng*). Före start är grafen en prognos och ägget visas som det blir.

1. Välj **kokgrad** med reglaget (zonerna löskokt, krämig och hårdkokt ligger i reglaget; tryck på i-knappen för en förklaring), uppvärmning, storlek och antal ägg. Medan du drar visar ägget målbilden.
2. Lägg äggen i kallt vatten, slå på plattan och tryck på ägget (**Start**).
3. **Manuellt:** tryck på ägget (*Det kokar*) när vattnet kokar. Uppvärmningstiden kan sparas som en **profil** (spis, vattnets starttemperatur, vattenmängd, antal ägg och tid till kok).
4. **Uppvärmningsprofil:** välj en sparad profil under Uppvärmning i stället för Manuellt. Tre finns från början: *Lägg äggen i kokande vatten* (lägg i äggen och tryck på ägget samtidigt), *Induktion (uppskattad)*, 6:00 till kok, och *Gammaldags spis (uppskattad)*, 11:00 till kok. Spistiderna är grova uppskattningar för 1,5 l vatten från 10 °C och 4 M-ägg. Eller välj en egen sparad profil, så räknar appen ut när det kokar. Kokar det tidigare kan du trycka *Det kokar redan* och uppdatera profilen.
5. Under kokningen visas tiden, grafen och en rad som beskriver hur gulan blir om du tar upp ägget just nu. *Stopp* (tryck två gånger på ägget) nollställer. Kokgrad, storlek och antal ägg går att ändra medan det kokar (uppvärmningen går inte att byta); drar du i den visas målbilden en stund och sedan ägget som det är nu.
6. Välj vad du gör när larmet går: *Häll av*, *Häll av + kallt* (spola i kallt vatten) eller *Kvar i vattnet* (plattan stängs av och äggen ligger kvar). Eftervärmen räknas med.

Tryck på …-knappen i grafens hörn (eller svep uppåt var som helst) för resten: först inställningarna (efter larmet, äggens temperatur och rumstemperatur, vatten och spis, kokpunkt), sedan profilerna och sist en beskrivning av fysiken. Appen öppnar i samma läge och med samma profil som senast. Inställningar och profiler sparas lokalt i webbläsaren.

## Skärmen och larmet

Appen försöker hålla skärmen tänd under kokningen (Wake Lock). Larmet spelas av sidan själv och hörs därför inte om skärmen låses. Byter du till en annan app och tillbaka räknas allt om från klockan, och en pågående kokning sparas i webbläsaren så att den fortsätter även om sidan laddas om.

## Fysiken

Appen simulerar tre saker: hur vattnet värms, hur värmen leds in i ägget och hur äggets proteiner koagulerar. Värden med en siffra inom hakparentes kommer från källorna längst ner. Övriga värden är antaganden och samlas under ”Antaganden utan källa”.

**1. Kokpunkt.** Vatten kokar när ångtrycket når lufttrycket. Lufttrycket räknas från höjden h (i meter) med standardatmosfären: p = 1013,25·(1 − 2,25577·10⁻⁵·h)^5,25588 hPa [1]. Kokpunkten T fås sedan ur Clausius–Clapeyrons ekvation, 1/T = 1/373,15 K − R·ln(p/1013,25 hPa)/L, med ångbildningsvärmet L = 40,66 kJ/mol vid 100 °C [2]. Det ger 99,9 °C på 25 m och 93,2 °C på 2000 m. Vädret ändrar lufttrycket med några tiotal hPa, och enligt samma ekvation flyttar 10 hPa kokpunkten ungefär 0,3 °C. Därför används bara höjden.

**2. Uppvärmning.** Plattan antas ge konstant effekt efter en startfördröjning τ. Vattnets temperatur blir då T(t) = T₀ + K·(t − τ·(1 − e^(−t/τ))), där T₀ är starttemperaturen och K uppvärmningstakten. K bestäms av mellantiden: när du trycker att det kokar har vattnet nått kokpunkten, eller 6 °C under den om du trycker vid första bubblorna. Med en sparad uppvärmningsprofil kommer mellantiden från profilen. Kokar du ett annat antal ägg än i profilen skalas tiden efter fördröjningen med kvoten mellan vattnets och äggens sammanlagda värmekapacitet. Vatten har specifika värmen 4,18 J/(g·K) [2] och ägg 3,7 J/(g·K) [3].

**3. Vattnet efter kokpunkten.** Vid fullt kok håller vattnet kokpunkten. Läggs äggen i kokande vatten kyler de vattnet enligt energibalansen, och plattan värmer tillbaka med effekten P = K·C, där C är vattnets och äggens värmekapacitet och K kommer från din senaste uppvärmning. Stängs plattan av håller vattnet kokpunkten så länge plattan har restvärme (tiden τ) och svalnar sedan exponentiellt mot rumstemperaturen, samtidigt som äggen tar värme ur vattnet. Vid sjud dras plattan ner när det kokar. Vattnet svalnar då på samma sätt som med avstängd platta tills det når sjudtemperaturen, och plattan håller det sedan där.

**4. Värmeledning i ägget.** Ägget räknas som ett homogent klot med samma volym som ägget, med densiteten 1,038 g/cm³, värmeledningsförmågan 0,54 W/(m·K) och specifika värmen 3,7 J/(g·K), samma förenkling och värden som hos Williams [3]. Värmeledningsekvationen i sfäriska koordinater, ∂T/∂t = α·(∂²T/∂r² + (2/r)·∂T/∂r) med α = k/(ρc), löses numeriskt med explicita finita differenser på 24 skal. Ytan antas ha vattnets temperatur så länge ägget ligger i vattnet.

**5. Efter larmet.** Gulans mitt fortsätter att bli varmare en stund efter att ägget tagits upp. Appen räknar med den eftervärmen och sätter larmet därefter. ”Häll av + kallt” ger äggets yta kallt vatten, ”Häll av” låter ägget avge värme till luften i kastrullen och ”Kvar i vattnet” låter vattnet svalna som vid avstängd platta. Beräkningen fortsätter 20 minuter efter larmet.

**6. Koagulering.** När äggets proteiner värms veckas de upp och binder till varandra, så att vitan och gulan stelnar. Det beskrivs som en första ordningens reaktion vars hastighet följer Arrhenius ekvation: dX/dt = k·(1 − X) med k = A·e^(−Eₐ/(RT)) [4]. Lösningen är X = 1 − e^(−∫k dt), där X är andelen koagulerat protein. För gulan är A = 2,72·10⁵⁰ s⁻¹ och Eₐ = 344,3 kJ/mol, för vitan A = 4,85·10⁶⁰ s⁻¹ och Eₐ = 418,5 kJ/mol [4]. De ger till exempel att gulan vid 70 °C koagulerar med tidskonstanten ungefär 1,5 minuter. Varje skal i ägget får sin egen koaguleringsgrad, och den färgar tvärsnittet och visas i procent. Gulans radie antas vara 0,71 av äggets, eftersom gulan väger ungefär 32 % och vitan 58 % av ett helt ägg [5], vilket gör gulan till drygt en tredjedel av innehållet. Vitans temperatur i grafen är tagen vid 0,85 av radien.

**7. Kokgrad.** Kokgraden anger hur långt gulans mitt har koagulerat, uttryckt på en temperaturskala som är lätt att känna igen. Kokgrad X betyder samma ∫k dt i gulans mitt som hos ett ägg på 58 g och 5 °C som läggs i kokande vatten (100 °C) och spolas kallt precis när mitten når X °C. Appen sätter larmet så att ditt förlopp ger samma värde. Därför ger samma kokgrad samma gula oavsett om du startar i kallt eller kokande vatten, sjuder eller låter äggen ligga kvar. Som jämförelse når gulans kant ungefär 63 °C i ett löskokt ägg enligt Williams, och i ett hårdkokt ägg bör gulan inte bli mycket varmare än 70 °C [3].

Höjden anges själv eller slås upp från telefonens position via Open-Meteos höjd-API.

### Antaganden utan källa

- Zongränserna 55 (löskokt–krämig) och 66 (krämig–hårdkokt) är satta efter vanliga koktider, ungefär 7 och 9 minuter i kokande vatten.
- Spisarnas startfördröjning (induktion 15 s, keramik 90 s, gjutjärn 180 s), plattans effekt när ingen uppvärmning finns att räkna på (1,8 kW) och att första bubblorna kommer 6 °C under kokpunkten.
- Sjud antas ligga 5 °C under kokpunkten. Sjud beskrivs ofta som strax under kokpunkten, men det finns inget exakt värde.
- Vattnet svalnar med tidskonstanten 40 minuter när plattan är avstängd (kastrull med lock).
- ”Häll av + kallt” ger ytan 15 °C. ”Häll av” räknar med värmeövergångstalet 25 W/(m²·K) mot luft på 30 °C.
- Ett verkligt ägg är en ellipsoid där gula, vita och skal har olika egenskaper. Di Lorenzo m.fl. använder till exempel olika värmeledningsförmåga och specifik värme för gula och vita [4].
- Koaguleringens parametrar är osäkra. Vega och Mercadé-Prieto mätte en aktiveringsenergi på ungefär 470 kJ/mol för gulans förtjockning, och gulan kan få struktur redan vid 56 °C [6]. Di Lorenzo m.fl. anger att deras värden kommer från Abbasnezhad m.fl. (2016) och Clark m.fl. (1981) [4].
- Exponenterna i A (10⁵⁰ och 10⁶⁰) är lästa ur webbversionen av artikelns tabell 4, där upphöjda tal visas otydligt. De ger rimliga koaguleringstider, men bör kontrolleras mot den tryckta tabellen.

## Källor

[1] Engineering ToolBox: Atmospheric Pressure vs. Elevation above Sea Level. https://www.engineeringtoolbox.com/air-altitude-pressure-d_462.html  
[2] Averill & Eldredge, General Chemistry: Principles, Patterns, and Applications, appendix F: Properties of Water. https://saylordotorg.github.io/text_general-chemistry-principles-patterns-and-applications-v1.0/s34-appendix-f-properties-of-water.html  
[3] C. D. H. Williams, The science of boiling an egg, University of Exeter. https://newton.ex.ac.uk/teaching/CDHW/egg  
[4] E. Di Lorenzo m.fl., Periodic cooking of eggs, Communications Engineering 4, 5 (2025). https://doi.org/10.1038/s44172-024-00334-w  
[5] USDA Food Safety and Inspection Service: Biology of eggs. https://www.fsis.usda.gov/sites/default/files/media_file/2021-06/03_Biology_Eggs_Final_04282021.pdf  
[6] C. Vega & R. Mercadé-Prieto, Culinary Biophysics: On the Nature of the 6X °C Egg, Food Biophysics 6, 152–159 (2011). https://doi.org/10.1007/s11483-010-9200-1  

## Filer

- `index.html` – hela appen i en fil (HTML, CSS, JavaScript, inga beroenden)
- `icon.svg`, `icon-512.png` – appikonen (även inbäddad i `index.html`)
