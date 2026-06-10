# Weather, sky & prayer times for Deir al-Balah, Gaza

A single-page, client-side web app in Arabic (right-to-left) showing live weather, a 7-day forecast, astronomy, Islamic prayer times and the Qibla direction for Deir al-Balah, Gaza. It also estimates the felt temperature inside a refugee tent, to make the living conditions there visible and quantifiable.

**Live:** <https://gaza-weather.deuza.bzh/>

![Built With Love](https://img.shields.io/badge/built%20with-%E2%9D%A4%20by%20DeuZa-red?style=plastic)
![Hack The Planet](https://img.shields.io/badge/hack-the--planet-black?style=plastic&logo=gnu&logoColor=white)

---

## What's on the page

The page is fixed on Deir al-Balah and loads everything on open:

- **Current weather** - temperature with a WMO icon and description, plus apparent temperature, relative humidity, wind speed, gusts, pressure, UV index, visibility, CAPE and cloud cover.
- **⛺ Felt temperature inside a tent** - an estimate of how hot or cold it feels inside a refugee tent (full model below).
- **📅 7-day forecast** - per day: weather icon, high and low temperature, sunshine hours, and precipitation when expected.
- **🔭 Astronomy**
  - *Sun*: sunrise, sunset and sunshine duration.
  - *Moon*: phase (eight named phases), illumination %, moonrise and moonset.
  - *Observation conditions*: a simple "seeing" score for stargazing (driven mainly by cloud cover), with a light-pollution map link.
- **🕌 Prayer times** - the six daily times (Fajr, Sunrise, Dhuhr, Asr, Maghrib, Isha) and the Hijri (Islamic calendar) date.
- **🕋 Qibla** - bearing and great-circle distance to Mecca.
- **Footer** - data credits and a Qur'anic verse (Surah Maryam, 96).

## How it works

- **Single static file.** One self-contained HTML + CSS + JavaScript page, fully client-side, with no backend and no build step. Right-to-left Arabic (`lang="ar" dir="rtl"`).
- **Live data:**
  - [Open-Meteo](https://open-meteo.com/) for current conditions and the 7-day forecast (CC BY 4.0);
  - [Al-Adhan](https://aladhan.com/) for prayer times and the Hijri date (method 5, Egyptian General Authority of Survey, the standard for Gaza and Palestine).
- **Computed locally, with no external call:**
  - sun and moon positions, via Jean Meeus' astronomical algorithms;
  - moon phase and illumination;
  - the Qibla bearing (great-circle);
  - the tent felt-temperature model (below).
- **Graceful degradation.** If the weather API fails, the locally computed astronomy still renders.

---

## ⛺ The tent felt-temperature model

> **Warning.** This is an *indication*, not a measurement. Without a sensor on site, no figure can be exact. The model aims to make the living conditions inside a tent visible and quantifiable, from public weather data alone. The real temperature also depends on unmodeled factors: tent colour, ventilation, condition, actual occupancy, ground.

---

## Inputs

All from the Open-Meteo API for Deir al-Balah, except the sun position which is computed locally.

| Symbol | Description | Source |
|---|---|---|
| `T`  | outdoor air temperature (°C) | `temperature_2m` |
| `Td` | outdoor dew point (°C) | `dew_point_2m` |
| `RH` | outdoor relative humidity (%) | `relative_humidity_2m` |
| `N`  | cloud cover, fraction 0 to 1 | `cloud_cover` / 100 |
| `V`  | wind speed (km/h) | `wind_speed_10m` |
| `h`  | sun elevation above the horizon (degrees) | local calc (Meeus) |

---

## Overview

```
                           solar gain
T_out + ΔT  ──>  T_tent     ΔT = max( G·S·C , B_occ )      (the "boost")
                  │
                  ├── hot   (T_tent >= 27°C) : Heat Index(T_tent, RH_tent)
                  ├── cold  (T_tent <= 10°C) : Wind Chill(T_tent, V)
                  └── mild  (in between)     : felt = T_tent
```

The boost `ΔT` gives the air temperature under the canvas. The final felt value follows, through a different index depending on whether it is hot or cold.

---

## 1. Geometric sunlight `S`

Dimensionless factor between 0 and 1: the amount of sun hitting the tent. Reconstructed by pure astronomy from date, time and latitude (sun elevation `h`, computed with Jean Meeus' algorithms already present in the page).

```
S = max(0, sin h)
```

- `S = 0` at night (sun below the horizon)
- `S ≈ 1` near the zenith
- intermediate values in the morning, evening and winter (low sun)

---

## 2. Cloud attenuation `C`

Dimensionless factor between 0.25 and 1, which reduces the solar gain as the sky clouds over. We use the empirical formula of Kasten and Czeplak (1980), established for global radiation as a function of cloud cover.

```
C = 1 - 0.75 · N^3.4
```

- clear sky (`N = 0`): `C = 1`
- fully overcast (`N = 1`): `C = 0.25`

Useful property: the cloudy/clear radiation ratio is independent of sun elevation, which lets the geometric term `S` and the cloud term `C` be separated cleanly.

---

## 3. Boost `ΔT` (core of the model)

An inhabited tent is always at least as warm as outside. The boost is the larger of two contributions:

```
ΔT_solar = G · S · C            (sun on the canvas)
ΔT       = max(ΔT_solar, B_occ)
```

with:

- `G = TENTE_GAIN_MAX`: maximum gain in full sun (see Constants)
- `B_occ = OCCUPANTS_BONUS`: floor from the occupants (body heat + thermal inertia)

**Why a `max` and not a sum.** By day, the measured solar gain already includes the occupants; adding them would double-count the bodies. By night the solar gain drops to zero, and the occupant floor keeps the tent above the outside. The `max` switches naturally between the two: the sun dominates by day, the bodies by night. An inhabited tent therefore never falls below the outside, which is consistent with measurements (see Sources, Ullal et al.) and with residents' own accounts.

On the page, this line's label states the dominant source: "الزيادة بفعل الشمس" (by the sun) if `ΔT_solar >= B_occ`, otherwise "الزيادة بوجود السكان" (by the presence of occupants).

---

## 4. Air temperature inside the tent

```
T_tent = T + ΔT
```

---

## 5. Relative humidity inside `RH_tent`

As the air warms under the canvas without added water vapour, its vapour content stays constant: its **dew point is conserved**, so its *relative* humidity drops. We recompute it with the Magnus formula (saturation vapour pressure `es`), otherwise the heat index would run away beyond its valid range.

```
es(t) = 6.1094 · exp( 17.625 · t / (t + 243.04) )      [hPa, t in °C]

RH_tent = 100 · es(Td) / es(T_tent)                    [%, clamped to 0..100]
```

`Td` is the outdoor dew point (unchanged inside in this simple model).

---

## 6. Regime switch

The felt value is computed differently depending on the air temperature inside the tent:

| Condition | Regime | Index used |
|---|---|---|
| `T_tent >= 27°C` | hot | Heat Index `(T_tent, RH_tent)` |
| `T_tent <= 10°C` and `V > 4.8 km/h` | cold | Wind Chill `(T_tent, V)` |
| `T_tent <= 10°C` and `V <= 4.8 km/h` | cold | `felt = T_tent` (no usable wind) |
| `10°C < T_tent < 27°C` | mild | `felt = T_tent` |

The two indices never overlap: the heat index only speaks above 27°C, the wind chill only below 10°C. One serves summer, the other winter.

---

## 7. Hot felt - Heat Index (NOAA / Rothfusz)

Rothfusz regression (NWS, SR 90-23). The heat index is defined for a **shaded, calm-air** location, which is exactly the inside of a tent once the air temperature is estimated. `T` in °F, `RH` in %.

First the simple Steadman form, averaged with `T`; if that is `>= 80°F`, the full regression is applied:

```
HI = -42.379 + 2.04901523·T + 10.14333127·RH
   - 0.22475541·T·RH - 0.00683783·T^2 - 0.05481717·RH^2
   + 0.00122874·T^2·RH + 0.00085282·T·RH^2 - 0.00000199·T^2·RH^2
```

plus two edge adjustments (very low `RH`, very high `RH`), then convert back to °C. The exact implementation is in the page source.

Intrinsic uncertainty of the regression: about ±0.7°C. Above 51°C felt, the exact figure is extrapolation, but the displayed danger level stays valid.

---

## 8. Cold felt - Wind Chill (NOAA / NWS, 2001)

NWS / Environment Canada wind chill. In Gaza, the coastal wind that cuts through the canvas is what makes the night cold dangerous. This index does **not** include humidity (NWS tests found it negligible, under 1°C effect). `T` in °F, `V` in mph.

```
WC = 35.74 + 0.6215·T - 35.75·V^0.16 + 0.4275·T·V^0.16
```

then convert back to °C. Valid for `T <= 10°C` and `V` above about 5 km/h.

---

## Constants to calibrate

The two empirical parameters are grouped at the top of the script and documented. They are the only levers to adjust once real measurements are available.

| Constant | Value | Meaning | Status |
|---|---|---|---|
| `TENTE_GAIN_MAX` | `12` | max air gain in full sun (°C) | provisional, from literature |
| `OCCUPANTS_BONUS` | `3` | floor from occupants, ~5 people (°C) | provisional, rough |

`TENTE_GAIN_MAX = 12` sits within the range measured by Ullal et al. (+9°C for a shaded tent, up to +17°C for a dark unshaded one). `OCCUPANTS_BONUS = 3` matches the net night gap measured for five people (+2.4 to +3.9°C).

---

## Displayed levels

### Hot - heat index (thresholds converted from NOAA 80 / 90 / 103 / 125 °F)

| Felt | Label | Colour |
|---|---|---|
| < 27°C | مريح (comfortable) | green |
| 27 to 32°C | حذر (caution) | yellow |
| 32 to 39°C | حذر شديد (extreme caution) | orange |
| 39 to 51°C | خطر (danger) | red |
| >= 51°C | خطر بالغ (extreme danger) | red |

### Cold - wind chill (tuned for shelter, hypothermia risk rather than frostbite)

| Felt | Label | Colour |
|---|---|---|
| >= 5°C | بارد (cold) | blue |
| 0 to 5°C | برد شديد (severe cold) | blue |
| < 0°C | خطر التجمد (freezing danger) | red |

### Mild

| Felt | Label | Colour |
|---|---|---|
| 10 to 27°C | معتدل (mild) | green |

---

## Assumptions and limits

- **Indication, not measurement.** See the warning at the top.
- **Inhabited tent.** The model assumes occupancy (the occupant floor). An empty tent could, on a clear dry night, fall slightly below the outside through radiative cooling. This is ignored because it is dominated by body heat in a lived-in tent.
- **Raw outdoor wind.** The wind chill uses the outdoor wind, on the basis that these tents barely block the draught. A reduction factor can be added if field feedback warrants it.
- **Wind chill without humidity.** The NOAA formula ignores humidity. In Gaza the cold is damp, so the real cold-felt is probably a little harsher than shown.
- **Heat index validity.** Above ~51°C felt, the exact figure is extrapolation; only the danger level stays reliable.
- **Sunlit tent.** `S` assumes the tent is exposed. A tent shaded part of the day would have its gain overestimated.

---

## Calibration / help wanted

The weakest part of the model is the two constants. A single real triplet is enough to calibrate `TENTE_GAIN_MAX`:

- a temperature measured **inside** the tent (a cheap kitchen or medical thermometer is fine),
- the time,
- the outdoor temperature for the same hour (which can come from Open-Meteo, so there is no need to measure outside).

If you can provide such a reading from Deir al-Balah, it will sharpen the figures for everyone. Note: most phone "thermometer" apps do not measure ambient air. They read the battery sensor or pull an online forecast, neither of which reflects the inside of a tent.

---

## Sources

- **Heat Index** - Rothfusz, L. P. (1990). *The Heat Index Equation*. NWS Technical Attachment SR 90-23. [Equation and adjustments](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml)
- **Wind Chill** - National Weather Service / Environment Canada (2001). *Wind Chill Temperature Index*. [weather.gov](https://www.weather.gov/safety/cold-wind-chill-chart)
- **Clouds** - Kasten, F., & Czeplak, G. (1980). *Solar and terrestrial radiation dependent on the amount and type of cloud*. Solar Energy, 24(2), 177-189.
- **Humidity** - improved Magnus form (August-Roche-Magnus), coefficients from Alduchov & Eskridge (1996), *Improved Magnus form approximation of saturation vapor pressure*, Journal of Applied Meteorology, 35(4), 601-609.
- **Tent thermal data** - Ullal, A., Aguacil, S., Vannucci, R., Yang, S., Goyette Pernot, J., Licina, D., Tombesi, P. (2022). *Comparing thermal performance of standard humanitarian tents*. Energy and Buildings, 264, 112035. DOI [10.1016/j.enbuild.2022.112035](https://doi.org/10.1016/j.enbuild.2022.112035). [Open access](https://arodes.hes-so.ch/record/9939)
- **Sun position** - Meeus, J. *Astronomical Algorithms* (2nd ed., 1998).
- **Weather data** - [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).
