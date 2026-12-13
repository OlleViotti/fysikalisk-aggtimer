# Fysikalisk äggtimer

En äggtimer för mobilen som räknar ut koktiden med en fysikalisk modell när äggen läggs i **kallt vatten** och plattan slås på samtidigt.

**Öppna appen:** https://olleviotti.github.io/fysikalisk-aggtimer/

På iPhone: öppna länken i Safari → Dela → *Lägg till på hemskärmen*.

## Så används den

1. Välj **kokgrad** med reglaget (zoner för löskokt, krämigt och hårdkokt visas ovanför; tryck på i-knappen för en förklaring), storlek, antal ägg och om äggen kommer från kylskåpet.
2. Lägg äggen i kallt vatten, slå på plattan och tryck **Starta**.
3. **Jag trycker:** tryck *Det kokar nu* när vattnet kokar. Uppvärmningstiden kan sparas som en **profil** (spis, vattnets starttemperatur, vattenmängd, antal ägg och tid till kok).
4. **Auto:** välj en profil. Tre finns från början: *Lägg äggen i kokande vatten* (lägg i äggen och tryck Starta samtidigt), *Induktion (uppskattad)*, 6:00 till kok, och *Gammaldags spis (uppskattad)*, 11:00 till kok. Spistiderna är grova uppskattningar för 1,5 l vatten från 10 °C och 4 M-ägg. Eller välj en egen sparad profil, så räknar appen ut när det kokar. Kokar det tidigare kan du trycka *Det kokar redan* och uppdatera profilen.
5. Under kokningen visas tiden, grafen över vattnets och gulans temperatur och en rad som beskriver hur gulan blir om du tar upp ägget just nu. Detaljerna finns i bladet som dras upp nerifrån.
6. Välj vad du gör när larmet går: *Häll av*, *Häll av + kallt* (spola i kallt vatten) eller *Kvar i vattnet* (plattan stängs av och äggen ligger kvar). Eftervärmen räknas med.

Startskärmen visar bara det viktigaste. Svep uppåt var som helst (eller tryck på pilen längst ner) för alla inställningar, profiler och en beskrivning av fysiken. Appen öppnar i samma läge och med samma profil som senast. Inställningar och profiler sparas lokalt i webbläsaren.

## Larm med låst skärm

En webbapp kan inte ringa när skärmen är låst. Appen kan i stället starta en genväg som ställer iPhones vanliga timer på tiden som är kvar. Det sker vid Starta i Auto, när man trycker att det kokar och vid +30 s. Första gången visas en guide.

1. Öppna **Genvägar**, tryck **+** och döp genvägen till exakt **Fysikalisk äggtimer**.
2. Lägg till åtgärden **Starta timer**, tryck på tiden och välj variabeln **Genvägsindata** med enheten sekunder.
3. Tryck **Testa** i appen. Du ska få en timer på 10 sekunder i Klocka.

Appen anropar `shortcuts://x-callback-url/run-shortcut?name=…&input=text&text=<sekunder>`. En pågående kokning sparas i webbläsaren, så att den fortsätter om sidan laddas om när man kommer tillbaka från Genvägar.

## Fysiken

1. **Kokpunkt.** Lufttrycket räknas från höjden över havet med standardatmosfären, p = 1013,25·(1 − 2,256·10⁻⁵·h)^5,256 hPa. Kokpunkten fås ur Clausius–Clapeyron med ångbildningsvärmet 40,66 kJ/mol. Höjden anges själv eller slås upp från positionen via Open-Meteos höjd-API. Vädrets tryck används inte, eftersom det flyttar kokpunkten mindre än 1 °C.
2. **Uppvärmning.** Plattan antas ge konstant effekt efter en startfördröjning τ (induktion 15 s, keramik 90 s, gjutjärn 180 s): T(t) = T₀ + K·(t − τ(1 − e^(−t/τ))). K bestäms av mellantiden, då vattnet når kokpunkten, eller 6 °C under den om man trycker vid första bubblorna. I Auto kommer mellantiden från profilen. Ett annat antal ägg än i profilen skalar tiden efter fördröjningen med kvoten mellan värmekapaciteterna (vatten 4,186 J/(g·K), ägg 3,7 J/(g·K)).
3. **Efter kokpunkten.** *Fullt kok* håller kokpunkten. *Sjud* antas ligga 5 °C under. Läggs äggen i kokande vatten kyler de vattnet enligt energibalansen (antal ägg, vikt och vattenmängd), och plattan värmer tillbaka. Plattans effektiva effekt i vattnet räknas baklänges ur uppvärmningen, P = K·C, där K är uppvärmningstakten efter fördröjningen och C vattnets och äggens värmekapacitet. Vid kokande vatten används den senast beräknade effekten, eller 1,8 kW om ingen finns. *Stänger av plattan* håller kokpunkten under restvärmen (τ). Sedan svalnar vattnet mot 21 °C med tidskonstanten 40 min, samtidigt som äggen tar värme ur vattnet enligt energibalansen.
4. **Ägget.** Ägget räknas som ett homogent klot med samma volym, med densitet 1,038 g/cm³, värmeledningsförmåga 0,54 W/(m·K) och specifik värme 3,7 J/(g·K) (Williams). Värmeledningsekvationen i sfäriska koordinater löses med explicita finita differenser (24 skal). Ytan har vattnets temperatur så länge ägget ligger i vattnet.
5. **Efter larmet.** *Häll av + kallt* ger ytan 15 °C. *Häll av* ger värmeövergång till luft (h = 25 W/(m²·K), 30 °C). *Kvar i vattnet* håller vattnet varmt under plattans restvärme (τ) och låter det sedan svalna som vid avstängd platta, med äggen i vattnet. Beräkningen sträcker sig 20 min efter larmet. Räcker det att stänga av plattan när det kokar för att gulan ska bli varmare än målet, så säger appen det.
6. **Kokgrad.** Stelningen räknas som en integral över tiden av en Arrhenius-faktor för temperaturen i gulans mitt, D = ∫ exp(−Eₐ/R·(1/T − 1/T₀)) dt, med Eₐ = 470 kJ/mol (Vega & Mercadé-Prieto 2011). *Kokgrad X* definieras som den integral ett M-ägg (58 g, 5 °C) i kokande vatten (100 °C) får när det spolas kallt just när mitten når X °C. Kokgraden är alltså ett mått på stelning uttryckt på en temperaturskala, inte en temperatur som nås. Larmet sätts så att det verkliga förloppet ger samma integral, så uppvärmning, sjud och eftervärme räknas med.
7. **Tvärsnittet och vitan.** *Vitan:* ovalbumin (ca 65 % av vitans protein) denatureras enligt irreversibel första ordningens kinetik, Ea ≈ 490 kJ/mol och halveringstid 37 min vid 72 °C (Weijers m.fl. 2003, pH 7). Andelen stelnad är 1 − e^(−∫k dt). *Gulan:* integralen (470 kJ/mol) uttrycks som den temperatur som under 1 minut ger samma integral och skalas från 56 °C, där gulan börjar få struktur enligt Vega & Mercadé-Prieto, till 72 °C. Vitans temperatur i grafen mäts vid 0,85·R och gulans radie antas vara 0,69·R.

### Antaganden utan källa

- Zongränserna 55 °C och 66 °C är satta efter vanliga koktider (ca 7 respektive 9 min i kokande vatten). Gulan börjar få struktur vid ca 56 °C enligt Vega & Mercadé-Prieto.
- Gulans stelningsgrad: övre gränsen 72 °C är ett antagande. Det finns ingen källa för gulans hastighetskonstant. Vitans kinetik är mätt vid pH 7, medan färsk äggvita har högre pH. Ovotransferrin ingår inte.
- Sjudtemperaturen, avsvalningens tidskonstant och spisarnas fördröjning är antaganden.
- Verkliga ägg är ellipsoider med gula, vita och skal som har olika egenskaper. Modellen behandlar ägget som ett homogent klot.

## Källor

- M. Weijers, P. A. Barneveld, M. A. Cohen Stuart & R. W. Visschers, *Heat-induced denaturation and aggregation of ovalbumin at neutral pH described by irreversible first-order kinetics*, Protein Science 12 (2003) 2693–2703. https://doi.org/10.1110/ps.03242803
- Mettler Toledo, *Egg protein denaturation* (DSC av äggvita, proteinandelar). https://www.mt.com/us/en/home/supportive_content/matchar_apps/MatChar_HB1004.html
- C. D. H. Williams, *The science of boiling an egg*, University of Exeter. https://newton.ex.ac.uk/teaching/CDHW/egg
- C. Vega & R. Mercadé-Prieto, *Culinary Biophysics: on the Nature of the 6X °C Egg*, Food Biophysics 6 (2011) 152–159. https://doi.org/10.1007/s11483-010-9200-1

## Filer

- `index.html` – hela appen i en fil (HTML, CSS, JavaScript, inga beroenden)
- `icon.svg`, `icon-512.png` – appikonen (även inbäddad i `index.html`)
