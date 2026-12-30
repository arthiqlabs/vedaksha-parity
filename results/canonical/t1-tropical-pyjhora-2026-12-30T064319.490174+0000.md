# vedaksha-parity run report

**Tier:** `t1-tropical`  
**Engine:** Vedaksha 11.2.2  
**Oracle:** PyJHora 4.8.7  
**Generated:** 2026-12-30T06:43:19.490174+00:00  
**Python:** 3.11.18

## Case parameters

- **birth_bank:** source_size=15790, count=200, seed=42, source=data/vedastro-15000-famous-births.csv

## Engine settings

| Setting | Value |
|---|---|
| ayanamsha | IndianOfficial |
| karaka_scheme | 8 |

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

1800 cases

| Disposition | Count | % |
|---|---|---|
| pass | 0 | 0.0% |
| review | 0 | 0.0% |
| fail | 0 | 0.0% |
| comparison_invalid | 0 | 0.0% |
| oracle_unsupported | 1800 | 100.0% |
| oracle_error | 0 | 0.0% |
| engine_error | 0 | 0.0% |

### Oracle-unsupported reasons (1800)

| Reason | Count |
|---|---|
| PyJHora adapter does not answer kind='tropical_position' — see settings(). | 1800 |

