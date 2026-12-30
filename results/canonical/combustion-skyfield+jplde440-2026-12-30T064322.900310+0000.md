# vedaksha-parity run report

**Tier:** `combustion`  
**Engine:** Vedaksha 11.2.2  
**Oracle:** Skyfield + JPL DE440 skyfield 1.55 + de440.bsp  
**Generated:** 2026-12-30T06:43:22.900310+00:00  
**Python:** 3.11.18

## Case parameters

- **birth_bank:** source_size=15790, count=200, seed=42, source=data/vedastro-15000-famous-births.csv

## Engine settings

| Setting | Value |
|---|---|
| ayanamsha | IndianOfficial |
| karaka_scheme | 7 |

## Oracle settings

| Setting | Value |
|---|---|
| kernel | vendor/kernels/de440.bsp |
| kernel_coverage | 1550-2650 (DE440) |
| delta_t_validity_window | ~1800-2100 (approximate calendar years) — see module docstring |
| frame | apparent geocentric ecliptic of date (epoch='date') |
| time_scale | case jd_ut treated as UT1 via Timescale.ut1_jd(); Skyfield applies its own UT1->TT->TDB tables internally |
| outer_planet_targets | Mars/Jupiter/Saturn answered from their DE440 system barycenter — no separate body-center segment exists in this kernel for them |
| speed | not provided |
| position | unsupported — DE440 is tropical-only; this harness's position case asks for sidereal. Answers tropical_position instead. |
| ayanamsha | unsupported — not an astronomical quantity; DE440 has no opinion on it |

## Results

1200 cases

| Disposition | Count | % |
|---|---|---|
| pass | 0 | 0.0% |
| review | 0 | 0.0% |
| fail | 0 | 0.0% |
| comparison_invalid | 0 | 0.0% |
| oracle_unsupported | 1200 | 100.0% |
| oracle_error | 0 | 0.0% |
| engine_error | 0 | 0.0% |

### Oracle-unsupported reasons (1200)

| Reason | Count |
|---|---|
| Skyfield + DE440 adapter does not answer kind='combustion' | 1200 |

