# Hi, I'm Beshoy Hanna 👋

**Computer Engineering student at the University of Debrecen, Hungary** · FPGA and digital design · embedded systems · LiDAR sensing · semiconductors

I build one hardware-focused project for every course I take, verify it (simulation, unit tests, formal proofs, CI) and test it on real hardware where I can. My BSc thesis is a **LiDAR-based distance-keeping controller for an autonomous model car**. I am looking for **FPGA / embedded / hardware internships in 2027**.

🌐 Portfolio: **[hannabeshoy.github.io](https://hannabeshoy.github.io)** · 💼 LinkedIn: **[beshoy-hanna-8b52213a0](https://www.linkedin.com/in/beshoy-hanna-8b52213a0)** · 📍 Debrecen, Hungary

## Featured projects

| Project | What it is | Status |
|---|---|---|
| [tablet-bottling-fpga](https://github.com/HannaBeshoy/tablet-bottling-fpga) | Verilog machine controller on a Nexys 4 DDR (Artix-7): keypad, counters, Moore FSM, 8-digit display | tested on the board |
| [tablet-bottling-formal](https://github.com/HannaBeshoy/tablet-bottling-formal) | Formal verification of that controller: BMC and k-induction (yosys-smtbmc, Z3), a hand-written DPLL SAT solver; found and fixed a real bug | proved |
| [fpga-mac-neuron](https://github.com/HannaBeshoy/fpga-mac-neuron) | Multiply-accumulate neuron accelerator in Verilog: ASM-chart controller, constant-time multiplier (timing side channel removed) | tested on the board |
| [mac-neuron-sky130](https://github.com/HannaBeshoy/mac-neuron-sky130) | From transistor to chip: standard cells in ngspice and the MAC neuron through an open chip flow on SkyWater 130 nm | simulated |
| [lidar-power-board](https://github.com/HannaBeshoy/lidar-power-board) | Power and interface board for a 2D LiDAR + FPGA: buck converter with type III compensation, level shifter, motor driver | simulated |
| [lidar-scan-filtering](https://github.com/HannaBeshoy/lidar-scan-filtering) | 2D LiDAR scan filtering: noise model, 7 filters compared, fixed-point median ready for an FPGA | simulated |
| [uart-ring-buffer](https://github.com/HannaBeshoy/uart-ring-buffer) | Lock-free SPSC ring buffer in C for UART on AVR, 2,323 unit checks, simavr self-test | CI |
| [esp32-network-node](https://github.com/HannaBeshoy/esp32-network-node) | ESP32 sensor node with its own SNMP agent and private MIB, 76 tests including fuzzing | CI |

More: [Java serial monitor](https://github.com/HannaBeshoy/java-serial-monitor) · [Pi serial logger in C](https://github.com/HannaBeshoy/pi-serial-logger) · [Pi gateway hardening](https://github.com/HannaBeshoy/pi-gateway-hardening) · [Pi → AWS pipeline](https://github.com/HannaBeshoy/pi-aws-pipeline) · [Cisco campus network](https://github.com/HannaBeshoy/ccna-campus-network) · [bearing anomaly detection (edge AI)](https://github.com/HannaBeshoy/bearing-anomaly-detection) · [A* on a LiDAR map](https://github.com/HannaBeshoy/astar-path-planning) · [all repositories](https://github.com/HannaBeshoy?tab=repositories)

## Skills

- **Hardware description and verification:** Verilog, Vivado, Xilinx ISE, Icarus Verilog, Yosys, SymbiYosys/yosys-smtbmc, functional coverage, fault injection
- **Boards and chips:** Nexys 4 DDR (Artix-7), Arduino/AVR, ESP32, Raspberry Pi, SkyWater 130 nm (OpenLane, ngspice)
- **Embedded and systems:** C, C++, POSIX/Linux, UART, I2C, SPI, SNMP, TCP/UDP, Cisco IOS
- **Analysis and software:** Python (NumPy, pandas, SciPy), MATLAB/Octave, Java, C#, SQL, LTspice, GitHub Actions
