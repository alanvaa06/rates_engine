<div align="center">

# rates_engine

**Deterministic SOFR rates engine: curves, futures convexity, swaps, options and hedging, with the evidence behind every number.**

[![CI](https://github.com/alanvaa06/rates_engine/actions/workflows/ci.yml/badge.svg)](https://github.com/alanvaa06/rates_engine/actions/workflows/ci.yml)
[![Docs](https://github.com/alanvaa06/rates_engine/actions/workflows/docs.yml/badge.svg)](https://alanvaa06.github.io/rates_engine/)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-3776ab?logo=python&logoColor=white)](https://github.com/alanvaa06/rates_engine/blob/main/pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/alanvaa06/rates_engine/blob/main/LICENSE)
[![Typed](https://img.shields.io/badge/typing-typed-informational)](https://github.com/alanvaa06/rates_engine/blob/main/src/rates_engine/py.typed)
[![Core deps](https://img.shields.io/badge/core%20deps-numpy%20%C2%B7%20pandas%20%C2%B7%20scipy-013243?logo=numpy&logoColor=white)](https://github.com/alanvaa06/rates_engine/blob/main/pyproject.toml)
[![MCP](https://img.shields.io/badge/MCP-server-6e40c9)](#the-mcp-server)

[Install](#install) · [Quickstart](#quickstart) · [CLI](#the-cli) · [MCP server](#the-mcp-server) · [What it refuses](#what-it-refuses) · [Evidence](#evidence) · [Honest limits](#honest-limits) · [Docs](#documents) · [Roadmap](#roadmap)

</div>

---

Curve construction (discount, zero, par, forward), SOFR futures with convexity
adjustment, OIS/IRS/FRA pricing under collateral discounting, key-rate and
duration risk, swap hedging with futures strips; swaptions, caps and floors
with Bachelier and Black, a SABR volatility cube, Nelson-Siegel and FOMC-step
curves, monotone-convex interpolation and an MCP server; and — since v0.3 — a
second currency, USD/MXN forwards and options, and a hedge-structure
comparator. Every result returns the number **and** the evidence it rests on.
No AI in runtime.

## At a glance

| | |
| --- | --- |
| **Distribution** | `finport-ratesengine` |
| **Import** | `rates_engine` |
| **CLI** | `rateng` (seven commands) |
| **MCP server** | `rateng-mcp` (the same seven commands as tools) |
| **Python** | 3.11+ (CI runs 3.11 to 3.14) |
| **Core dependencies** | numpy, pandas, scipy — and nothing else |
| **Refusals** | thirty-three named exceptions, each with an exit code |
| **API reference** | <https://alanvaa06.github.io/rates_engine/>, rendered from the docstrings on every push to `main` |

Conventions mirror [`alanvaa06/optimization_engine`](https://github.com/alanvaa06/optimization_engine)
(`finport-optengine`).

## What's inside

| Area | Capabilities |
| --- | --- |
| **Curves** | OIS-SOFR bootstrap from fixings and SR1/SR3 futures; discount, zero, par and forward views; Nelson-Siegel and FOMC-step curves; monotone-convex interpolation; opt-in Treasury par proxy for the long end |
| **Futures** | SR1/SR3 with Ho-Lee and Hull-White convexity adjustment |
| **Linear pricing** | OIS, IRS and FRA under collateral discounting |
| **Risk** | DV01, key-rate DV01, effective duration and money convexity |
| **Hedging** | Futures-strip hedges with a shock table; a hedge-structure comparator that reports trade-offs, never a recommendation |
| **Options & volatility** | Black and Bachelier swaptions, caps and floors; a SABR volatility cube |
| **FX / MXN** | A second currency carried in the type; BMV calendar; TIIE curve; USD/MXN forwards with the cross-currency basis kept separate; Garman-Kohlhagen with vanna-volga and four explicit delta conventions |

## Architecture

Dependencies point down through layers with a meaning; `tests/test_layering.py`
forbids sideways and upward imports.

```mermaid
flowchart TD
    A["cli · mcp_server<br/>adapters"] --> B["app<br/>config → domain → payload"]
    B --> C["reporting · hedging"]
    C --> D["risk<br/>one bump → DV01, key rates, greeks"]
    D --> E["pricing<br/>PV, par, options, FX forward"]
    E --> F["curves · volatility · instruments"]
    F --> G["market · models"]
    G --> H["conventions<br/>day count, calendars, IMM, indices"]
    H --> I["core<br/>errors, evidence, results, money"]
```

The full layer map and extension points are in
[`docs/architecture/ARCHITECTURE.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/architecture/ARCHITECTURE.md).

## Install

```bash
pip install finport-ratesengine            # curves, pricing, risk, hedging, options
pip install "finport-ratesengine[config]"  # + YAML configs for the CLI
pip install "finport-ratesengine[mcp]"     # + the rateng-mcp server
```

Options, the SABR cube and the parametric curves are all core: the extras buy
a config format and a transport, never a calculation.

## Quickstart

```python
from datetime import date, timedelta

from rates_engine import (
    CurveSet, FuturesNode, OISSwap, RealizedStubNode,
    bootstrap_discount_curve, dv01, imm_date, key_rate_dv01,
    next_imm_on_or_after, par_rate, shock_table, strip_hedge,
)

as_of = date(2026, 1, 15)
start = imm_date(2026, 3)

# A realised stub, then two years of SR3 quarters quoted at a flat 4%.
instruments = [
    RealizedStubNode(end=start, accrual_factor=1.0 + 0.04 * ((start - as_of).days / 360.0))
]
period = start
for index in range(9):
    following = next_imm_on_or_after(period + timedelta(days=1))
    instruments.append(
        FuturesNode(start=period, end=following, forward_rate=0.04, label=f"SR3-{index + 1}")
    )
    period = following

curve = bootstrap_discount_curve(as_of, tuple(instruments))
curve_set = CurveSet(curve.curve)
print(f"worst residual   {max(abs(r) for r in curve.residuals_bp.values()):.2e} bp")
print(f"data quality     {curve.evidence.worst_quality.value}")

# A two-year payer OIS on 100 million, struck at its own par rate.
swap = OISSwap(effective=start, maturity=period, fixed_rate=0.04, notional=100_000_000.0)
swap = OISSwap(
    effective=start, maturity=period,
    fixed_rate=par_rate(swap, curve_set).value, notional=100_000_000.0,
)
print(f"par rate         {swap.fixed_rate * 100:.4f}%")
print(f"DV01             {dv01(swap, curve_set).value:,.2f} USD/bp")

profile = key_rate_dv01(swap, curve_set, (0.5, 1.0, 1.5, 2.0))
print(f"key rates sum to {profile.total:,.2f} USD/bp")

hedge = strip_hedge(swap, tuple(instruments), as_of=as_of)
print(f"SR3 contracts    {hedge.total_contracts:,.1f}")
print(f"hedge ratio      {hedge.hedge_ratio:.6f}")

worst = shock_table(hedge).table.set_index("shock_bp").loc[-100.0]
print(f"net at -100bp    {worst.net_pnl:,.0f} USD ({worst.net_per_dv01_bp:.2f} bp)")
```

```text
worst residual   5.97e-12 bp
data quality     observed
par rate         4.0537%
DV01             -21,870.07 USD/bp
key rates sum to -21,870.07 USD/bp
SR3 contracts    878.0
hedge ratio      -1.000000
net at -100bp    -31,288 USD (-1.39 bp)
```

That output is verified by `tests/test_readme_quickstart.py`, which runs every
Python block on this page and compares the first one's output line for line.

## The CLI

```bash
rateng describe --json                      # capabilities; needs no config
rateng bootstrap --config config.json --json   # curve plus its four views
rateng price --config config.json --json       # pv, par, annuity, every risk measure
rateng hedge --config config.json --json       # contracts per period plus the shock table
rateng list-instruments --json              # what this build prices, and what each needs
rateng fx-forward --config fx.json --json      # CIP forward, with the basis kept separate
rateng hedge-structures --config fx.json --json  # eight structures, costed side by side
```

`python scripts/write_example_config.py config.json` writes a config to start
from, and `rateng describe --json` lists every config key under `config`,
with its units, its default and the commands that read it.
`fixings.SOFR.values: [{"date": "2025-09-17", "rate": 0.043}, ...]` gives
`price` and `hedge` the history a swap that has started needs. Dates are
SIFMA business days and rates are decimals. A row on a closed day, a rate
beyond 20%, or a recent fixing the swap reads far off the curve's
overnight rate is refused by its path; when the rate is right and the
market moved, `fixings.SOFR.check_against_curve: false` waives that last
check. With
`--json`, stdout is exactly one parseable document and all narration goes
to stderr. Exit code 1 means the inputs are unusable, 2 means the
calculation is impossible.

## The MCP server

```bash
pip install "finport-ratesengine[mcp]"
rateng-mcp
```

Seven tools, the same seven commands. Each one is literally the callable the
CLI dispatches to, so a tool's answer is byte-identical to the corresponding
`--json` document rather than a second serialisation kept in step by hand,
and a failure arrives as the same error document the CLI prints.
The server is transport: it writes no file, opens no socket and invokes no
model, and `tests/test_mcp_server.py` asserts all three by running the
handlers under guards that make the first two fatal.

Without the SDK the module still imports, and `build_server()` names the
extra that installs it instead of raising `ModuleNotFoundError`.

## What it refuses

A missing fixing is never interpolated. An unimplemented convention never
falls back to a default. A Treasury par yield never enters a curve without
being declared. A key rate is never extrapolated past the curve. A duration is
never divided by a zero price — a par swap is worth nothing, so
`effective_duration` raises and points you at `dv01` and `money_convexity`.
Macaulay and modified duration need a yield, and therefore a bond, so they
raise rather than being approximated by effective duration under their own
names. A swap, FRA, cap, floor or swaption that has started is never valued
as if it had not: paid periods drop out, fixed ones need their published
fixing, and an expired swaption is refused. A config key the schema does
not document is never ignored, and a value of the wrong shape is never read
as something else: a typo, or a string where a list belongs, is refused by
path anywhere in the file, with the key it probably meant.

A currency never mixes with another: discounting a peso cashflow on a dollar
curve raises rather than returning a number, and there is no implicit
conversion anywhere, because converting needs a rate, a date and a quoting
convention. A delta never names a strike until the convention is stated —
FX has four, and they differ by hundreds of pips. A Mexican convention this
build could not verify is never presented as one it knows: every peso result
names what it assumed and can be made to refuse outright. And the engine
never recommends a hedge: it compares them and reports the trade-off as
labelled axes, with no function anywhere whose name contains `recommend`.

A volatility is never a bare float, and never converted between normal and
lognormal, because there is no such conversion — only an at-the-money
equivalence, named for what it is. A lognormal model is never used on a
non-positive forward. A volatility cube never interpolates across expiry or
tenor: filling a strike inside a quoted smile is a model fitted to data,
filling a missing slice is a model fitted to a different slice. An asymptotic
expansion never returns a negative volatility.

Thirty-three named exceptions, each with an exit code and an entry in
[`docs/ERRORS.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/ERRORS.md)
saying whether it is recoverable and what to do about it.

## Evidence

Evidence nests rather than flattens, so a degradation recorded deep in the
chain is still visible at the top:

```python
from datetime import date, timedelta

from rates_engine import (
    CurveSet, FuturesNode, OISSwap, RealizedStubNode,
    bootstrap_discount_curve, imm_date, next_imm_on_or_after, strip_hedge,
)
from rates_engine.core.diagnostics import quality_report

as_of = date(2026, 1, 15)
start = imm_date(2026, 3)
instruments = [
    RealizedStubNode(end=start, accrual_factor=1.0 + 0.04 * ((start - as_of).days / 360.0))
]
period = start
for index in range(9):
    following = next_imm_on_or_after(period + timedelta(days=1))
    instruments.append(
        FuturesNode(start=period, end=following, forward_rate=0.04, label=f"SR3-{index + 1}")
    )
    period = following

curve = bootstrap_discount_curve(as_of, tuple(instruments))
swap = OISSwap(effective=start, maturity=period, fixed_rate=0.0405, notional=100_000_000.0)
hedge = strip_hedge(swap, tuple(instruments), as_of=as_of)

print(hedge.evidence.worst_quality.value)
print(hedge.evidence.sources[0].produced_by)
print(quality_report(hedge.evidence)["depth"], "levels deep")
```

which prints

```text
observed
curves.bootstrap_discount_curve
2 levels deep
```

A curve built on Treasury par yields standing in for OIS par marks every node
it touches, records a degradation naming the swap spread as an unquantified
bias, and carries both into any price or hedge built on it — without the
pricing or hedging code knowing what a proxy is.

## Honest limits

- **The CME whitepaper goldens are skipped.** 779 contracts, a 3.3304% IMM par
  coupon and +22,292 USD at minus a hundred basis points are the only
  third-party numbers this package is measured against, and the build
  environment could not reach the whitepaper or CME's published settlements.
  The tolerances are unchanged and the tests activate the moment the fixtures
  land in `tests/fixtures/cme_published/`. Nothing was faked in their place;
  see that directory's README. The sign of that last figure is itself
  unconfirmed: in this engine a hedged payer always nets negative and a
  hedged receiver positive (the residual is half the swap's money convexity
  times the shock squared), so the whitepaper may hedge the receiver;
  `tests/test_golden_cme.py` says what to check in the PDF.
- **The SIFMA calendar is checked against the SOFR publication record, not
  SIFMA's own list.** It agrees with FRED's SOFR series on every weekday from
  3 April 2018 to 14 October 2026. Later dates are its rules: an unscheduled
  closure cannot be known in advance, and Juneteenth on a Saturday (first on
  19 June 2027) is the one rule the record has not exercised. Closures before
  2018 are not encoded. Good Friday is a holiday every year, including years
  when SIFMA recommends only an early close, because no SOFR is published on
  it.
- **The dual-curve solver is validated on synthetic inputs.** No free source
  of Term SOFR par or basis swap quotes exists, so v1 proves the solver rather
  than a market fit, and every such result declares
  `inputs_origin="synthetic"`.
- **The SR1 contract notional is assumed**, not read from the contract spec.
  The evidence says `notional_source="assumed"`, and every hedge contract
  sized at the SR1 tick, whoever gave it, carries an `sr1_notional_assumed`
  degradation.
- **Hagan's SABR expansion and Hagan-West's interpolation are transcribed**
  from secondary sources. What stands in for reading them: the limits each
  formula must satisfy, a Monte Carlo of the SABR process the expansion
  approximates, and — for Hagan-West — the positivity property the paper is
  about, asserted on shapes that go negative with the collar switched off.
- **The v2 fixtures are constructed.** No free source of swaption quotes
  exists. Each is built from a shape the model being fitted cannot reproduce
  — a quadratic smile for SABR, a Svensson curve for Nelson-Siegel, a
  tick-rounded strip for the FOMC path — so the residual measures the model
  and not the solver. Each says so in its provenance sibling.
- **SABR's β is fixed, not calibrated.** With one smile, β and ρ are close to
  unidentifiable. The choice travels in every calibration payload.
- **No MXN convention is verified.** Banxico, ISDA and CME are all unreachable
  from the build environment, and QuantLib — the one substantive source that
  is — has no TIIE index at all. The TIIE day count, the 28-day coupon period,
  the TIIE 28 versus TIIE de Fondeo distinction, the TIIE 28 fixing lag and
  the SIE series identifiers are assumptions, named in `UNRESOLVED_MXN`,
  carried as a degradation on every peso result that rests on them (the
  TIIE 28 lag not on TIIE de Fondeo), and refusable with
  `strict_conventions=True`. Resolving them shortens a tuple and changes
  nothing else.
- **The Mexican calendar is the BMV's, not Banxico's.** Different lists, and
  the diff has not been made. See `tests/fixtures/bmv_holidays.csv`.
- **There is no default FX delta convention, and no default ATM convention.**
  Same reason. Asking for a strike without stating one raises.
- **Vanna-volga is not arbitrage free.** Past the quoted pillars the
  volatility is held flat and the reading is marked unreliable rather than
  extrapolated into a negative density.

[`docs/RESEARCH.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/RESEARCH.md)
maps every formula to its source and says whether that source was read
directly.

## Documents

The links point at `main` on GitHub so that they also open from PyPI, which
renders this page without the repository beside it.

| Document | Path |
| --- | --- |
| API reference | [alanvaa06.github.io/rates_engine](https://alanvaa06.github.io/rates_engine/) |
| Agent notes | [`AGENTS.md`](https://github.com/alanvaa06/rates_engine/blob/main/AGENTS.md) |
| Refusal contract | [`docs/ERRORS.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/ERRORS.md) |
| Formula provenance | [`docs/RESEARCH.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/RESEARCH.md) |
| Releasing | [`docs/RELEASING.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/RELEASING.md) |
| Architecture: layers, packages, extension points | [`docs/architecture/ARCHITECTURE.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/architecture/ARCHITECTURE.md) |
| Original design (phase 1) | [`docs/design/2026-09-16-rates-engine-design.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/design/2026-09-16-rates-engine-design.md) |
| PRD-001 v1 | [`docs/forge/prd/001-v1-curves-futures-swaps.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/forge/prd/001-v1-curves-futures-swaps.md) |
| Plan-design v1 | [`docs/forge/plan/001-v1-plan-design.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/forge/plan/001-v1-plan-design.md) |
| PRD-002 v2: swaptions, vol cube, MCP | [`docs/forge/prd/002-v2-swaptions-vol-mcp.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/forge/prd/002-v2-swaptions-vol-mcp.md) |
| PRD-003 v3: MXN, FX forwards and options | [`docs/forge/prd/003-v3-fx-mxn-hedging.md`](https://github.com/alanvaa06/rates_engine/blob/main/docs/forge/prd/003-v3-fx-mxn-hedging.md) |
| Changelog | [`CHANGELOG.md`](https://github.com/alanvaa06/rates_engine/blob/main/CHANGELOG.md) |

Design documents are in Spanish; paper titles in English. `[[wikilinks]]`
point to the author's private knowledge base and do not resolve here.

## Roadmap

1. **v0.1** (PRD-001): OIS-SOFR bootstrap from fixings, SR1/SR3
   futures and an opt-in Treasury par proxy for the long end; four curve
   views; Ho-Lee and Hull-White convexity; OIS, IRS and FRA pricing; DV01,
   key-rate DV01 and the duration conventions; strip hedge with a shock table.
2. **v0.2** (PRD-002): Black and Bachelier swaptions, caps and
   floors, a SABR vol cube, Nelson-Siegel and FOMC-step curves,
   monotone-convex interpolation, an MCP server.
3. **v0.3** (PRD-003): a second currency carried in the type,
   the BMV calendar, a TIIE curve that marks every convention it could not
   verify, USD/MXN forwards with the cross-currency basis kept separate,
   Garman-Kohlhagen with vanna-volga and four explicit delta conventions, a
   CFA Level III hedge-structure comparator, and the hedging policy as data.
4. **v0.4** (this release): the package in layers, instruments that carry
   their rate index, curves calibrated to real swaps, and the corrections of
   the 2026-10-15 review: trades that have started valued on their fixings,
   and a refusal wherever a wrong number used to come back with exit code 0.

Planned for v1.1: `FixedRateBond`, which brings Macaulay and modified
duration with it, and a real quote source for the dual-curve solver.

## Authors

Alan Vazquez, CFA ([@alanvaa06](https://github.com/alanvaa06)) and Eduardo Ramos, CFA
([@EERamos](https://github.com/EERamos)).

## License

MIT. See [`LICENSE`](https://github.com/alanvaa06/rates_engine/blob/main/LICENSE).
