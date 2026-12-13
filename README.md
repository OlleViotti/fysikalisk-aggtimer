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

1. **Kokpunkt.** Lufttrycket räknas från höjden över havet med standardatmosfären, p = 1013,25·(1 − 2,256·10⁻⁵·h)^5,256 hPa. Kokpunkten fås ur Clausius–Clapeyron med ångbildningsvärmet 40,66 kJ/mol. Höjden anges själv eller slås upp från positionen via Open-Meteos höjd-API. Vädrets tryck används inte, eftersom det flyttar kokpunkten mindre än 1 °C.
2. **Uppvärmning.** Plattan antas ge konstant effekt efter en startfördröjning τ (induktion 15 s, keramik 90 s, gjutjärn 180 s): T(t) = T₀ + K·(t − τ(1 − e^(−t/τ))). K bestäms av mellantiden, då vattnet når kokpunkten, eller 6 °C under den om man trycker vid första bubblorna. Med en sparad uppvärmningsprofil (i stället för Manuellt) kommer mellantiden från profilen. Ett annat antal ägg än i profilen skalar tiden efter fördröjningen med kvoten mellan värmekapaciteterna (vatten 4,186 J/(g·K), ägg 3,7 J/(g·K)).
3. **Efter kokpunkten.** *Fullt kok* håller kokpunkten. *Sjud* antas ligga 5 °C under. Läggs äggen i kokande vatten kyler de vattnet enligt energibalansen (antal ägg, vikt och vattenmängd), och plattan värmer tillbaka. Plattans effektiva effekt i vattnet räknas baklänges ur uppvärmningen, P = K·C, där K är uppvärmningstakten efter fördröjningen och C vattnets och äggens värmekapacitet. Vid kokande vatten används den senast beräknade effekten, eller 1,8 kW om ingen finns. *Stänger av plattan* håller kokpunkten under restvärmen (τ). Sedan svalnar vattnet mot rumstemperaturen (inställning, 20 °C från början) med tidskonstanten 40 min, samtidigt som äggen tar värme ur vattnet enligt energibalansen.
4. **Ägget.** Ägget räknas som ett homogent klot med samma volym, med densitet 1,038 g/cm³, värmeledningsförmåga 0,54 W/(m·K) och specifik värme 3,7 J/(g·K) (Williams). Värmeledningsekvationen i sfäriska koordinater löses med explicita finita differenser (24 skal). Ytan har vattnets temperatur så länge ägget ligger i vattnet.
5. **Efter larmet.** *Häll av + kallt* ger ytan 15 °C. *Häll av* ger värmeövergång till luft (h = 25 W/(m²·K), 30 °C). *Kvar i vattnet* håller vattnet varmt under plattans restvärme (τ) och låter det sedan svalna som vid avstängd platta, med äggen i vattnet. Beräkningen sträcker sig 20 min efter larmet. Räcker det att stänga av plattan när det kokar för att gulan ska bli varmare än målet, så säger appen det.
6. **Kokgrad.** Koaguleringen räknas som en första ordningens reaktion, dX/dt = A·exp(−Eₐ/RT)·(1 − X), så X = 1 − exp(−∫k dt). För gulan gäller A = 2,72·10⁵⁰ s⁻¹ och Eₐ = 344,3 kJ/mol (Di Lorenzo m.fl. 2025). *Kokgrad X* definieras som den integral ∫k dt som gulans mitt får hos ett M-ägg (58 g, 5 °C) i kokande vatten (100 °C) som spolas kallt just när mitten når X °C. Kokgraden är alltså ett mått på koagulering uttryckt på en temperaturskala, inte en temperatur som nås. Larmet sätts så att det verkliga förloppet ger samma integral.
7. **Tvärsnittet och vitan.** Varje skal i ägget får koaguleringsgraden X = 1 − exp(−∫k dt). Vitan räknas med A = 4,85·10⁶⁰ s⁻¹ och Eₐ = 418,5 kJ/mol, gulan med värdena ovan (Di Lorenzo m.fl. 2025, tabell 4, där hämtade från Abbasnezhad m.fl. 2016 och Clark m.fl. 1981). Gulans radie antas vara 0,69·R. Vitans temperatur i grafen mäts vid 0,85·R.

### Antaganden utan källa

- Zongränserna 55 och 66 är satta efter vanliga koktider (ca 7 respektive 9 min i kokande vatten). Gulan börjar få struktur vid ca 56 °C enligt Vega & Mercadé-Prieto.
- Sjud antas ligga 5 °C under kokpunkten. Sjud definieras ofta som strax under kokpunkten, utan något exakt värde.
- Avsvalningens tidskonstant (40 min) och spisarnas startfördröjning är antaganden.
- Exponenterna i Di Lorenzos A-värden (10⁵⁰ och 10⁶⁰) är lästa ur en textversion av artikeln och bör kontrolleras mot originalets tabell 4. Med dem blir tidskonstanten ca 9 min för gula vid 65 °C och ca 16 s för vita vid 80 °C.
- Verkliga ägg är ellipsoider med gula, vita och skal som har olika egenskaper. Modellen behandlar ägget som ett homogent klot.

## Källor

- E. Di Lorenzo m.fl., *Periodic cooking of eggs*, Communications Engineering 4, 5 (2025). https://doi.org/10.1038/s44172-024-00334-w
- C. D. H. Williams, *The science of boiling an egg*, University of Exeter. https://newton.ex.ac.uk/teaching/CDHW/egg
- C. Vega & R. Mercadé-Prieto, *Culinary Biophysics: on the Nature of the 6X °C Egg*, Food Biophysics 6 (2011) 152–159. https://doi.org/10.1007/s11483-010-9200-1

## Filer

- `index.html` – hela appen i en fil (HTML, CSS, JavaScript, inga beroenden)
- `icon.svg`, `icon-512.png` – appikonen (även inbäddad i `index.html`)
