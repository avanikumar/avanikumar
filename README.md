<div align="center">

# Avani Kumar

### RTL Design · Functional Verification · Computer Architecture

B.Tech, Electronics and Communication Engineering · Gujarat Technological University · Batch of 2027

<a href="https://linkedin.com/in/avxnikumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/avanikumar"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
<a href="mailto:avani.rkumar5@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>

</div>

---

## Profile

Electronics and Communication Engineering student with a Minor in Internet of Things. My work covers digital design in SystemVerilog and the verification of that design: self-checking testbenches, scoreboard-based checking, comparison against reference models, random-program regression, code coverage, fault injection to measure testbench effectiveness, and automated regression in continuous integration. I treat verification as an engineering discipline in its own right: every claim about a design is backed by a test that is able to fail.

---

## Technical Skills

**Hardware Description and Verification**

<img src="https://img.shields.io/badge/SystemVerilog-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Verilog-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Self--Checking%20Testbenches-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Scoreboards-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Reference%20Model%20Checking-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Random%20Regression-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Code%20Coverage-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Fault%20Injection-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Waveform%20Debug-1F2937?style=flat-square"/>

**Design Concepts**

<img src="https://img.shields.io/badge/Clock%20Domain%20Crossing-374151?style=flat-square"/> <img src="https://img.shields.io/badge/Gray--Code%20Pointers-374151?style=flat-square"/> <img src="https://img.shields.io/badge/RISC--V%20RV32I-374151?style=flat-square"/> <img src="https://img.shields.io/badge/Datapath%20and%20Control-374151?style=flat-square"/> <img src="https://img.shields.io/badge/Pipelining%20and%20Hazard%20Handling-374151?style=flat-square"/> <img src="https://img.shields.io/badge/Computer%20Architecture-374151?style=flat-square"/>

**Tools and Automation**

<img src="https://img.shields.io/badge/Icarus%20Verilog-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/Verilator-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/GTKWave-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/RISC--V%20GCC-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/> <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

**Programming**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>

---

## Projects

### <a href="https://github.com/avanikumar/rv32i-5stage-pipelined-core"><u>RV32I 5-Stage Pipelined RISC-V Core</u></a> &nbsp;<img src="https://img.shields.io/badge/December%202026-f5f5f5?style=flat-square&logoColor=333"/>

A 32-bit RISC-V processor in SystemVerilog, with a single-cycle core and a five-stage pipelined core, verified against a C++ reference simulator.

- Designed a **five-stage pipelined RV32I core** with **data forwarding**, a **load-use stall** and a **branch and jump flush**, alongside a single-cycle core with byte and halfword loads and stores
- Built a **C++ reference simulator** and a **Python random-program generator**; the RTL trace matches the reference instruction by instruction on **200+ random programs** per configuration and on **bare-metal C tests** compiled with RISC-V GCC
- Added a **Verilator** testbench with an **exact cycle-count model** (CPI 1.32 on the C programs) and measured **98.4% line** and **91.7% branch coverage**
- Evaluated the testbench by injecting **41 deliberate faults**, including **25 pipeline faults**; all 41 were detected
- Wrote a **Python RV32I assembler** and supporting tools, validated by **43 pytest tests**
- Runs the complete regression through **GitHub Actions** on every commit
- **Limitations:** no CSRs or exceptions, aligned memory accesses only, not synthesised and not run on an FPGA

<img src="https://img.shields.io/badge/SystemVerilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/C%2B%2B-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Verilator-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Python-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/pytest-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GitHub%20Actions-f5f5f5?style=flat-square&logoColor=333"/>

---

### <a href="https://github.com/avanikumar/async-fifo-verification"><u>Asynchronous FIFO: Design and Verification</u></a> &nbsp;<img src="https://img.shields.io/badge/December%202026-f5f5f5?style=flat-square&logoColor=333"/>

A dual-clock FIFO in SystemVerilog, verified with a self-checking testbench and a fault-injection study.

- Designed an asynchronous FIFO with **Gray-coded read and write pointers** and **two-flop synchronizers**, generating the full flag in the write clock domain and the empty flag in the read clock domain
- Developed a **self-checking testbench with a scoreboard** that verifies data integrity, ordering and flag behavior across **288 transferred words**
- Evaluated testbench effectiveness by injecting **6 deliberate RTL faults**: **5 were detected**; the sixth, a single-flop synchronizer, is a metastability hazard that functional simulation cannot expose, and is documented as a known limitation
- Automated the full regression with **GitHub Actions**, executed on every push

<img src="https://img.shields.io/badge/SystemVerilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Icarus%20Verilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GTKWave-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Bash-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GitHub%20Actions-f5f5f5?style=flat-square&logoColor=333"/>

---

## Engineering Approach

- **Verification first.** Each block is tested before integration, and each test is checked against a deliberately faulty design to confirm that it can fail.
- **Automation by default.** Regressions run in continuous integration, so a faulty commit is visible immediately.
- **Documented limits.** Known gaps in coverage and scope are recorded alongside results.

---

## Contact

<a href="mailto:avani.rkumar5@gmail.com"><img src="https://img.shields.io/badge/Email-avani.rkumar5%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"/></a> <a href="https://linkedin.com/in/avxnikumar"><img src="https://img.shields.io/badge/LinkedIn-avxnikumar-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>

---

<div align="center">

*B.Tech in Electronics and Communication Engineering | Gujarat Technological University | Batch of 2027*

</div>
