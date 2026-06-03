# 🚦 Traffic Light Controller

A **SystemVerilog** implementation of a traffic light controller using a **Finite State Machine (FSM)**. The design manages traffic signal outputs for four road directions across six timed phases, cycling continuously in hardware.

---

## 📁 Project Structure

```
Traffic-Light-Controller/
├── traffic_light_controller.sv      # RTL design module
├── traffic_light_controller_tb.sv   # Simulation testbench
└── README.md                        # This file
```

---

## 🧠 Design Overview

The controller is a synchronous Moore FSM with an internal counter-based timer. It generates 3-bit light signals for four directions:

| Signal    | Road            |
|-----------|-----------------|
| `light_M1`| Main Road 1     |
| `light_M2`| Main Road 2     |
| `light_MT`| Main Turn Lane  |
| `light_S` | Side Road       |

### Light Encoding (3-bit one-hot)

| Value   | Colour    |
|---------|-----------|
| `3'b001`| 🟢 Green  |
| `3'b010`| 🟡 Yellow |
| `3'b100`| 🔴 Red    |

---

## 🔄 State Machine

The FSM cycles through **6 states** with fixed clock-cycle durations:

| State | Duration | M1     | M2     | MT     | S      |
|-------|----------|--------|--------|--------|--------|
| S1    | 7 cycles | Green  | Green  | Red    | Red    |
| S2    | 2 cycles | Green  | Yellow | Red    | Red    |
| S3    | 5 cycles | Green  | Red    | Green  | Red    |
| S4    | 3 cycles | Yellow | Red    | Yellow | Red    |
| S5    | 3 cycles | Red    | Red    | Red    | Green  |
| S6    | 2 cycles | Red    | Red    | Red    | Yellow |

**Total cycle: 22 clock cycles → returns to S1.**

---

## 📌 Module Interface

```systemverilog
module Traffic_light_controller (
    input        clk,       // System clock
    input        rst,       // Asynchronous active-high reset
    output reg [2:0] light_M1,  // Main Road 1 signal
    output reg [2:0] light_S,   // Side Road signal
    output reg [2:0] light_MT,  // Main Turn signal
    output reg [2:0] light_M2   // Main Road 2 signal
);
```

### Timing Parameters

```systemverilog
parameter sec7 = 7;  // S1 green phase
parameter sec5 = 5;  // S3 green phase
parameter sec3 = 3;  // S4 / S5 phases
parameter sec2 = 2;  // S2 / S6 yellow phases
```

---

## 🧪 Testbench

The testbench (`traffic_light_controller_tb.sv`) provides:

- **100 MHz clock** — toggles every 5 ns
- **Reset pulse** — held for 10 ns then released
- **1000 ns simulation window** — covers multiple full FSM cycles
- **VCD waveform dump** — outputs `dump.vcd` for GTKWave analysis

---

## ▶️ Simulation

### Using Icarus Verilog (open-source)

```bash
# Compile
iverilog -g2012 traffic_light_controller.sv traffic_light_controller_tb.sv -o traffic

# Run simulation
vvp traffic

# View waveforms
gtkwave dump.vcd
```

### Compatible Simulators

| Simulator      | Type                  |
|----------------|-----------------------|
| Icarus Verilog | Open-source           |
| ModelSim       | Industry standard     |
| QuestaSim      | Industry standard     |
| Vivado Sim     | Xilinx FPGA toolchain |
| Synopsys VCS   | Enterprise            |

---

## ⚙️ Design Details

- **FSM type:** Moore (outputs depend only on current state)
- **Reset:** Asynchronous active-high — returns FSM to S1 and clears counter
- **Counter width:** 4-bit (`reg [3:0] count`) — supports durations up to 15 cycles
- **Coding style:** Separate `always` blocks for sequential logic and combinational output (clean RTL practice)
- **Default state:** FSM defaults to S1 on undefined states, preventing lock-up

