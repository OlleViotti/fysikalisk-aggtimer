# Perfect Eggs

A phone egg timer that works out the cooking time with a physical model: how the water heats up, how heat is conducted into the egg and how the egg proteins coagulate.

**Open the app:** https://olleviotti.github.io/fysikalisk-aggtimer/

On iPhone: open the link in Safari → Share → *Add to Home Screen*.

## How to use it

The app has a single screen: the egg at the top and a graph below. The first time, a short guide shows one tip at a time. It can be skipped and shown again under the i button.

- **The egg** is both the timer and the button (only the egg itself, not the area around it). The time is shown in the egg, and the text in the yolk shows what a tap does: *Start*, *Boiling*, *Stop* (two taps) and *Done*. Before you start, the egg shows how it will turn out; while cooking, how it is right now.
- **The target** under the egg shows how the yolk will turn out and the doneness. Tap it to set the doneness.
- **The graph** shows the water, white and yolk temperatures and the coagulation of the white and the yolk. The phases are shown as bands: *Heating*, *Boiling* and *Cooling*. Tap a phase for its options. The menus open at the top of the screen, so you can watch the graph change.
  - *Heating:* how the app knows when the water boils: *I tap when it boils* (stove, rolling boil or first bubbles, amount of water), *Saved profile* or *Water already boiling*. The water and egg start temperatures are set here too.
  - *Boiling:* full boil or simmer, and the boiling point (altitude, entered or from your location).
  - *Cooling:* drain and rinse cold, or just drain, with the temperature of the rinsing water or of the air in the pot.
- **Tabs to drag:** water and egg start temperature (left axis), doneness (right axis) and the cooling line.
- **4 eggs · M** at the top left: number and size.
- **The i button** at the top right: the explanation of doneness, tips, the physics, the guide again and reset.

When you tap that it boils, the app asks whether to save the heating as a profile (stove, water start temperature, amount of water, number of eggs and time to boil). With a profile the app works out when it boils. If it boils earlier, tap *Boiling already* and you can update the profile. Two estimated profiles are included: induction 6:00 and old electric stove 11:00 to boil, for 1.5 l of water from 10 °C and 4 medium eggs.

While cooking you can change the doneness, the boiling and cooling options, and the size and number of eggs. The heating and the start temperatures are fixed. When the alarm goes off, the app tells you what to do with the eggs. Settings and profiles are stored locally in the browser.

## Tips

**Runny yolk with a firm white.** Choose *Water already boiling*, use eggs straight from the fridge and rinse in ice water (set the cold water to about 2 °C under Cooling). The hot water sets the white before the heat reaches the yolk, and the ice water stops the carry-over heat quickly. In the app’s model, at doneness 50 the white ends up 92 % coagulated this way, against 85 % when starting in cold water and rinsing at 15 °C.

**Save energy: use less water.** Heating the water takes most of the energy. Bringing 1.5 l from 10 °C to the boil takes about 0.16 kWh; 0.75 l takes half that. Four eggs take only about 0.02 kWh. Just covering the eggs is enough. Set the amount of water under Heating so the timing stays right.

**Lid on, and simmer rather than boil hard.** A lid and a lower heat reduce the losses to steam. The yolk cooks the same as long as the water stays near the boiling point. The app does not calculate the evaporation, so it cannot say how much you save.

**At altitude, set your altitude.** Water boils at a lower temperature higher up, so the eggs need longer. In the app’s model, an egg from the fridge put into boiling water needs 8:11 for doneness 63 at sea level, 8:38 at 1000 m and 9:09 at 2000 m.

**Set the start temperatures.** An egg from the fridge needs noticeably longer than one at room temperature: about 1 minute more when put into boiling water, according to the model.

## The screen and the alarm

The app tries to keep the screen on while cooking (Wake Lock). The alarm is played by the page itself and is therefore not heard if the screen locks. If you switch to another app and back, everything is recalculated from the clock, and a running cook is saved in the browser so that it continues even if the page reloads.

## The physics

The app simulates three things: how the water heats up, how heat is conducted into the egg, and how the egg proteins coagulate. Values followed by a number in brackets come from the sources at the bottom. Other values are assumptions and are listed under “Assumptions without a source”.

**1. Boiling point.** Water boils when its vapour pressure reaches the air pressure. The air pressure is calculated from the altitude h (in metres) with the standard atmosphere: p = 1013.25·(1 − 2.25577·10⁻⁵·h)^5.25588 hPa [1]. The boiling point T then follows from the Clausius–Clapeyron equation, 1/T = 1/373.15 K − R·ln(p/1013.25 hPa)/L, with the heat of vaporisation L = 40.66 kJ/mol at 100 °C [2]. This gives 99.9 °C at 25 m and 93.2 °C at 2000 m. The weather changes the air pressure by a few tens of hPa, and by the same equation 10 hPa moves the boiling point by about 0.3 °C. That is why only the altitude is used.

**2. Heating.** The hob is assumed to deliver constant power after a start-up delay τ. The water temperature is then T(t) = T₀ + K·(t − τ·(1 − e^(−t/τ))), where T₀ is the start temperature and K the heating rate. K is set by the split time: when you tap that it boils, the water has reached the boiling point, or 6 °C below it if you tap at the first bubbles. With a saved profile the split time comes from the profile. If you cook a different number of eggs than in the profile, the time after the delay is scaled by the ratio of the total heat capacity of water and eggs. Water has a specific heat of 4.18 J/(g·K) [2] and egg 3.7 J/(g·K) [3].

**3. The water after it boils.** At a full boil the water stays at the boiling point. If the eggs go into boiling water, they cool the water according to the energy balance, and the hob heats it back with the power P = K·C, where C is the heat capacity of water and eggs and K comes from your latest heating. When simmering, the heat is turned down when the water boils. The water stays at the boiling point while the hob still has residual heat (the time τ), then cools exponentially towards room temperature while the eggs take heat from the water, until it reaches the simmering temperature, where the hob keeps it.

**4. Heat conduction in the egg.** The egg is treated as a homogeneous sphere with the same volume as the egg, with a density of 1.038 g/cm³, a thermal conductivity of 0.54 W/(m·K) and a specific heat of 3.7 J/(g·K), the same simplification and values as Williams [3]. The heat equation in spherical coordinates, ∂T/∂t = α·(∂²T/∂r² + (2/r)·∂T/∂r) with α = k/(ρc), is solved numerically with explicit finite differences on 24 shells. The surface is assumed to have the water temperature while the egg is in the water.

**5. After the alarm.** The centre of the yolk keeps getting warmer for a while after the egg is taken out. The app accounts for this carry-over heat and sets the alarm accordingly. “Drain and rinse cold” gives the egg surface the temperature of the cold water (a setting). “Drain” lets the egg lose heat to the air in the pot (the air temperature is a setting). The calculation continues 20 minutes after the alarm.

**6. Coagulation.** When the egg proteins are heated they unfold and bind to each other, so that the white and the yolk set. This is described as a first-order reaction whose rate follows the Arrhenius equation: dX/dt = k·(1 − X) with k = A·e^(−Eₐ/(RT)) [4]. The solution is X = 1 − e^(−∫k dt), where X is the fraction of coagulated protein. For the yolk A = 2.72·10⁵⁰ s⁻¹ and Eₐ = 344.3 kJ/mol, for the white A = 4.85·10⁶⁰ s⁻¹ and Eₐ = 418.5 kJ/mol [4]. At 70 °C, for example, this gives the yolk a coagulation time constant of about 1.5 minutes. Each shell of the egg gets its own degree of coagulation, which colours the cross-section and is shown as a percentage. The yolk radius is taken as 0.71 of the egg’s, because the yolk weighs about 32 % and the white 58 % of a whole egg [5], making the yolk just over a third of the contents. The white temperature in the graph is taken at 0.85 of the radius.

**7. Doneness.** Doneness says how far the centre of the yolk has coagulated, expressed on a temperature scale that is easy to recognise. Doneness X means the same ∫k dt at the centre of the yolk as in a 58 g egg at 5 °C that is put into boiling water (100 °C) and rinsed cold just as the centre reaches X °C. The app sets the alarm so that your run gives the same value. That is why the same doneness gives the same yolk whether you start in cold or boiling water, boil or simmer. For comparison, Williams says the edge of the yolk reaches about 63 °C in a soft-boiled egg, and that the yolk of a hard-boiled egg should not get much warmer than 70 °C [3].

The altitude is entered by hand or looked up from the phone’s location with Open-Meteo’s elevation API.

### Assumptions without a source

- The zone limits 55 (soft–creamy) and 66 (creamy–hard) are set from common cooking times, about 7 and 9 minutes in boiling water.
- The start-up delay of the hobs (induction 15 s, ceramic 90 s, cast iron 180 s), the hob power when there is no heating to calculate from (1.8 kW) and that the first bubbles appear 6 °C below the boiling point.
- Simmering is assumed to be 5 °C below the boiling point. Simmering is often described as just below boiling, but there is no exact value.
- On the way down to the simmering temperature, the water cools with a time constant of 40 minutes (pot with a lid) towards a room temperature of 20 °C.
- The defaults 15 °C for the rinsing water and 30 °C for the air in the drained pot, and the heat transfer coefficient 25 W/(m²·K) between egg and air.
- A real egg is an ellipsoid where yolk, white and shell have different properties. Di Lorenzo et al., for example, use different thermal conductivity and specific heat for yolk and white [4].
- The coagulation parameters are uncertain. Vega and Mercadé-Prieto measured an activation energy of about 470 kJ/mol for the thickening of the yolk, and the yolk can begin to set as low as 56 °C [6]. Di Lorenzo et al. state that their values come from Abbasnezhad et al. (2016) and Clark et al. (1981) [4].
- The exponents in A (10⁵⁰ and 10⁶⁰) are read from the web version of the article’s Table 4, where superscripts are shown unclearly. They give reasonable coagulation times but should be checked against the printed table.

## Sources

[1] Engineering ToolBox: Atmospheric Pressure vs. Elevation above Sea Level. https://www.engineeringtoolbox.com/air-altitude-pressure-d_462.html  
[2] Averill & Eldredge, General Chemistry: Principles, Patterns, and Applications, appendix F: Properties of Water. https://saylordotorg.github.io/text_general-chemistry-principles-patterns-and-applications-v1.0/s34-appendix-f-properties-of-water.html  
[3] C. D. H. Williams, The science of boiling an egg, University of Exeter. https://newton.ex.ac.uk/teaching/CDHW/egg  
[4] E. Di Lorenzo et al., Periodic cooking of eggs, Communications Engineering 4, 5 (2025). https://doi.org/10.1038/s44172-024-00334-w  
[5] USDA Food Safety and Inspection Service: Biology of eggs. https://www.fsis.usda.gov/sites/default/files/media_file/2021-06/03_Biology_Eggs_Final_04282021.pdf  
[6] C. Vega & R. Mercadé-Prieto, Culinary Biophysics: On the Nature of the 6X °C Egg, Food Biophysics 6, 152–159 (2011). https://doi.org/10.1007/s11483-010-9200-1  

## Files

- `index.html` – the whole app in one file (HTML, CSS, JavaScript, no dependencies)
- `icon.svg`, `icon-512.png` – the app icon, dark version (also embedded in `index.html`)
- `icons/` – the icon in dark and light versions (`icon-modes.png`), the adaptive browser-tab icon (`icon-adaptive.svg`) and the earlier candidates (`icon-choices.png`)
