# vedaksha-parity run report

**Tier:** `houses`  
**Engine:** Vedaksha 11.2.2  
**Oracle:** Swiss Ephemeris (backend not reported by these calls) 2.10.03  
**Generated:** 2026-12-30T06:43:20.871003+00:00  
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
| sidereal_mode | SIDM_LAHIRI |
| ayanamsha_mode | true |
| flags | FLG_SIDEREAL \| FLG_SPEED, FLG_SWIEPH requested |
| require_swieph | False |
| backends_used | {'NOT_REPORTED': 930} |

## Results

930 cases

| Disposition | Count | % |
|---|---|---|
| pass | 930 | 100.0% |
| review | 0 | 0.0% |
| fail | 0 | 0.0% |
| comparison_invalid | 0 | 0.0% |
| oracle_unsupported | 0 | 0.0% |
| oracle_error | 0 | 0.0% |
| engine_error | 0 | 0.0% |

### Raw delta statistics

Disposition counts depend on this project's own provisional tolerance bands. These distributions do not -- they are computed directly from every row's raw delta, independent of any pass/review/fail threshold, and are the primary evidence a disposition count only summarizes.

| Field | n | mean | median | RMS | P90 | P95 | P99 | max |
|---|---|---|---|---|---|---|---|---|
| worst_delta_arcsec | 930 | 0.0089 | 0.0090 | 0.0103 | 0.0153 | 0.0164 | 0.0199 | 0.0342 |

