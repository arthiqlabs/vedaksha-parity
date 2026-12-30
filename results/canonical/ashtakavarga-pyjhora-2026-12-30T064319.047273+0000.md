# vedaksha-parity run report

**Tier:** `ashtakavarga`  
**Engine:** Vedaksha 11.2.2  
**Oracle:** PyJHora 4.8.7  
**Generated:** 2026-12-30T06:43:19.047273+00:00  
**Python:** 3.11.18

## Case parameters

- **sweep:** from=2451545.0, to=2453365.0, step_days=60.0

## Engine settings

| Setting | Value |
|---|---|
| ayanamsha | IndianOfficial |
| karaka_scheme | 7 |

## Oracle settings

| Setting | Value |
|---|---|
| ayanamsha | LAHIRI — global module state, see module docstring |
| independence_from_swisseph | Measured, not confirmed — see module docstring |
| combustion | Binary (Combust/None only), no DeeplyCombust distinction |
| location | synthetic/neutral (0.0 deg, 0.0 deg, UTC) |
| chara_dasha | Real location required. Narayana dasha exists in PyJHora but is not wired — Chara is the pilot |
| karakas | 8-scheme via get_chara_karakas — compare against Engine(karaka_scheme="8"); rank 4 emitted as Vedaksha's own "Matrikaraka", not PyJHora's "Maitrikaraka" |
| scope | position/ayanamsha not built here — a separate scope decision, not a circularity finding |

## Results

930 cases

| Disposition | Count | % |
|---|---|---|
| pass | 0 | 0.0% |
| review | 0 | 0.0% |
| fail | 0 | 0.0% |
| comparison_invalid | 0 | 0.0% |
| oracle_unsupported | 930 | 100.0% |
| oracle_error | 0 | 0.0% |
| engine_error | 0 | 0.0% |

### Oracle-unsupported reasons (930)

| Reason | Count |
|---|---|
| PyJHora adapter does not answer kind='ashtakavarga' — see settings(). | 930 |

