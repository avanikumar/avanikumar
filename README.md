<div align="center">

# Avani Kumar

**ASIC Design and Verification** · B.Tech ECE '27, Gujarat Technological University

<a href="https://linkedin.com/in/avxnikumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="mailto:avani.rkumar5@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>

</div>

---

## Summary

Final-year Electronics and Communication Engineering student (Minor in Internet of Things) focused on **RTL design and functional verification**. I write RTL in SystemVerilog and then try to break it: self-checking testbenches with scoreboards, deliberate bug injection to measure whether the tests actually catch faults, and CI that re-runs everything on every commit.

**Looking for:** ASIC design verification and digital design internships (2027).

---

## Skills

| Area | What I use |
|---|---|
| HDL | SystemVerilog, Verilog |
| Verification | Self-checking testbenches, scoreboards, bug-injection testing, waveform debug (GTKWave) |
| Design topics | Clock domain crossing (Gray-code pointers, synchronizers), RV32I ISA, datapath and control design |
| Scripting and automation | Python, pytest, Bash, Git, GitHub Actions CI |
| Simulators | Icarus Verilog |

---

## Projects

### Asynchronous FIFO: Design and Verification
[Repository](https://github.com/avanikumar/async-fifo-verification) · SystemVerilog · Icarus Verilog · GTKWave · GitHub Actions

| | |
|---|---|
| **Design** | Dual-clock FIFO with Gray-coded read/write pointers and two-flop synchronizers. Full flag generated in the write domain, empty flag in the read domain. |
| **Verification** | Self-checking testbench with a scoreboard checking data order and flags. 288 words transferred, all checks pass. |
| **Test quality** | Injected 6 deliberate bugs into the RTL. 5 are detected. The 6th (single-flop synchronizer) is a metastability case that functional simulation cannot expose, and is documented as a known limit. |
| **Automation** | GitHub Actions runs the simulation on every push. |

---

### RV32I RISC-V CPU Core *(in progress)*
[Repository](https://github.com/avanikumar/rv32i-5stage-pipelined-core) · SystemVerilog · Python · pytest · GitHub Actions

| | |
|---|---|
| **Done** | 10-operation ALU, 32x32 register file (x0 hardwired to zero), immediate generator and control decoder, each with a self-checking testbench. Single-cycle core running assembled programs (arithmetic, load/store, branches, jumps, loop) with register and memory checks. |
| **Tooling** | Python RV32I assembler with 20 pytest tests; its output is executed on the core in CI. |
| **Automation** | GitHub Actions runs every test on each push. |
| **Next** | 5-stage pipeline: pipeline registers, data forwarding, load-use stall, branch flush, then comparison against a reference RISC-V simulator. |

---

## How I Verify

- **A test only counts if it can fail.** I break the design on purpose and confirm the testbench reports it.
- **Every check is automated.** Tests run in CI on every commit, so a regression shows up immediately.
- **Known gaps are written down.** My FIFO README documents the one bug my testbench cannot detect and why.

---

## Education

**B.Tech, Electronics and Communication Engineering** · Gujarat Technological University, Rajkot · 2023 to 2027
Minor in Internet of Things

---

## Contact

[avani.rkumar5@gmail.com](mailto:avani.rkumar5@gmail.com) · [linkedin.com/in/avxnikumar](https://linkedin.com/in/avxnikumar)
