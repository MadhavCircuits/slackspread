# SlackSpread: IR drop hotspot detection and reduction on PicoRV32

Physical design study on the PicoRV32 RISC-V core (RV32I, default configuration) using Cadence Genus 21.1, Innovus 21.1 and Voltus, with the GPDK045 45 nm library.

**Goal:** find the VDD IR drop hotspot, reduce it, and keep timing clean.

## Headline result (placement stage, pre-CTS)

Cell currents are scaled by 40 to create a hotspot (stress test), with 2 supply points per net. All three runs draw about 96.5 mA.

| VDD drop | Control | Padding (151 cells) | Extra stripe pair |
|---|---|---|---|
| Hotspot worst | 55.4 mV | 55.3 mV | **46.9 mV** |
| Hotspot average | 40.7 mV | 40.0 mV | **36.9 mV** |
| Chip worst | 58.5 mV | 59.0 mV | **47.8 mV** |
| VSS worst bounce | 60.3 mV | 60.3 mV | **50.0 mV** |
| Setup WNS | +0.001 ns | 0.000 ns | +0.001 ns |

* Slack-aware padding gave **no significant reduction**.
* One added VDD/VSS stripe pair over the hotspot reduced its worst VDD drop by **15 %** with setup timing met.

![Added stripe](images/08_added_stripe.png)

## Limitations

* **Post-route timing did not close.** After CTS and routing, setup WNS was -0.068 ns (control) and -0.545 ns (stripe). After post-route optimisation the control was -0.183 ns; the stripe design was not re-optimised. IR was not measured on routed designs.
* One design, one run per case, and no test of a stripe placed away from the hotspot, so the value of hotspot-guided placement is not yet isolated.
* Currents come from assumed switching activity (0.2), not simulation.
* The delay sensitivity used for hotspot thresholds (0.02 ns per 1 % drop) is an estimate.
* Hold and setup use the slow corner only.

## Layout

The original folder layout is kept so that relative paths in the scripts still work.

| Folder | Contents |
|---|---|
| `rtl/` | PicoRV32 source (ISC licence, see file header) |
| `syn/` | Genus scripts, clock sweep outputs (1.0 to 4.0 ns), logs |
| `pnr/` | Innovus and Voltus scripts, Python tools, cell tables, reports |
| `results/` | Summary tables extracted from the reports |
| `images/` | Screenshots and VDD IR maps |
| `docs/` | Phase I proposal slides (written before these results) |

## Flow and scripts

| Step | Script (run from) |
|---|---|
| Synthesis, 2.6 ns | `CLK_PERIOD=2.6 genus -f picorv32_genus_demo.tcl` (`syn/`) |
| Floorplan, power grid, placement | `innovus_place.tcl` (`pnr/`, timing setup `mmmc.tcl`) |
| Slack and power dump | `innovus_dump.tcl` |
| Build cell table | `build_table.py`, then `merge_table.py` |
| Hotspot detection | `python3 find_hotspots_lite.py --floor 5.6 --spec 6.0 --tile 20 --eps 6 --minpts 10` |
| Padding | `padding_v2.tcl` (hotspot cells with slack >= 0.2 ns), applied by `innovus_pad_v2.tcl` |
| Control | `innovus_ctrl_v2.tcl` |
| Stripe | `innovus_stripe.tcl` |
| Power | `innovus_power_{v2,ctrl2}.tcl` (run from `v2_power/`, `ctrl2_power/`) |
| IR analysis | `innovus_ir_{v2,ctrl2,stripe}.tcl` |
| Routing | `route_{ctrl,stripe}.tcl`, then `opt_{ctrl,stripe}.tcl` |
| Recheck numbers | `python3 verify_results.py` |

`padding_v2.tcl` was generated with:

```
awk -F, '$10=="0" && $7>=0.2 {gsub(/\\/,"",$1); print "specifyInstPad {" $1 "} -left 2 -right 2"}' cells_labeled.csv
```

## About the other runs

| Folder | Status |
|---|---|
| `rail_results_ctrl2/core_25C_avg_2` | Valid control |
| `rail_results_ctrl2/core_25C_avg_1`, `rail_results_final/core_25C_avg_2` | **Invalid:** wrong current file (88.5 mA) |
| `rail_results_strong`, `rail_results_scale1` | Unscaled currents, not comparable |
| `rail_results`, `_before`, `_control`, `_final`, `_pad*`, `baseline*/` | Earlier exploratory runs |
| `padding.tcl`, `padding_808.tcl`, `make_padding.py` | Earlier padding attempts |

## Not included

Foundry libraries (LIB, LEF, QRC), saved Innovus databases, per-cell current files (`.ptiavg`), DEF files and session logs. To reproduce, you need your own licensed Cadence tools and GPDK045, and must edit the library paths in the scripts.

`compare_iv.py` and `compare_v2.py` read `VDD.iv`, which on the server appears to be a link; in this copy the data is in `VDD.avg.iv`.

A stray line in `opt_ctrl.tcl` and `opt_stripe.tcl` was corrected in this copy to `timeDesign -postRoute -hold ...`.
