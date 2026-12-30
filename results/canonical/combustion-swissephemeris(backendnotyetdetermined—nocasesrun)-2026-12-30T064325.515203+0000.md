# vedaksha-parity run report

**Tier:** `combustion`  
**Engine:** Vedaksha 11.2.2  
**Oracle:** Swiss Ephemeris (backend not yet determined — no cases run) 2.10.03  
**Generated:** 2026-12-30T06:43:25.515203+00:00  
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
| sidereal_mode | SIDM_LAHIRI |
| ayanamsha_mode | true |
| flags | FLG_SIDEREAL \| FLG_SPEED, FLG_SWIEPH requested |
| require_swieph | False |
| backends_used | no cases run yet |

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
| Swiss Ephemeris adapter does not answer kind='combustion' | 1200 |

