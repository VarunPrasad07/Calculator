# 4-bit Calculator (Verilog)

Structural 4-bit calculator built from separate adder, subtractor (2's complement), multiplier and divider modules under a top-level `calculator` with operation select.

| Design | RTL | Testbench | Schematic | Simulation |
|---|---|---|---|---|
| **Calculator** | [`adder.v`](adder.v), [`calculator.v`](calculator.v), [`divider.v`](divider.v), [`multiplier.v`](multiplier.v), [`substractor.v`](substractor.v) | — | [view](Calculator_sch.png) | [view](calculator_sim.png) |

## How to simulate
```bash
cd <design_folder>
iverilog -o sim *.v && vvp sim
```

## Tools
Verilog HDL · Icarus Verilog / Verilator

---
Author: **Varun Prasad S** · [GitHub](https://github.com/VarunPrasad07) · [LinkedIn](https://www.linkedin.com/in/varunprasad07/)
