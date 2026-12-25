<div align="center">

# Avani Kumar

**B.Tech in Electronics and Communication Engineering | Gujarat Technological University | Minor in Internet of Things**

<a href="https://linkedin.com/in/avxnikumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/avanikumar"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
<a href="mailto:avani.rkumar5@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>

</div>

---

## About

Final-year Electronics and Communication Engineering student at **Gujarat Technological University**, focused on **digital design and design verification**. I build RTL in SystemVerilog and verify it with self-checking testbenches, bug-injection studies and CI, so that every claim about a design is backed by a test that can fail.

I also have a machine learning background, with explainable and deployable ML systems (see below).

Open to **ASIC design verification** and **digital design internships**.

---

## Focus Areas

- RTL design in SystemVerilog and Verilog
- Self-checking testbenches, scoreboards and directed plus random testing
- Verifying that tests really catch bugs, by injecting faults into the design
- Clock domain crossing: Gray-code pointers and synchronizers
- Computer architecture: RISC-V, pipelining, hazards (in progress)
- Automated regression with GitHub Actions
- Machine learning: tree-based models, SHAP explainability, deployment

---

## Hardware and Verification Projects

### <a href="https://github.com/avanikumar/async-fifo-verification"><u>Asynchronous FIFO Design and Verification</u></a> &nbsp;<img src="https://img.shields.io/badge/December%202026-f5f5f5?style=flat-square&logoColor=333"/>

Gray-code asynchronous FIFO in SystemVerilog with a self-checking testbench, a bug-injection study and CI.

- Designed a dual-clock FIFO with Gray-coded read and write pointers and two-flop synchronizers; the full flag is generated in the write domain and the empty flag in the read domain
- Wrote a self-checking testbench with a scoreboard that checks data order and flags; it passes with 288 words transferred
- Injected 6 deliberate bugs into the design to test the testbench itself: 5 are detected; the 6th (a single-flop synchronizer) is a metastability case that functional simulation cannot expose, and is documented as a known limit
- Added GitHub Actions CI that runs the simulation on every push

<img src="https://img.shields.io/badge/SystemVerilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Icarus%20Verilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GTKWave-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GitHub%20Actions-f5f5f5?style=flat-square&logoColor=333"/>

---

### <a href="https://github.com/avanikumar/rv32i-5stage-pipelined-core"><u>RV32I RISC-V CPU Core</u></a> (in progress) &nbsp;<img src="https://img.shields.io/badge/December%202026%20to%20Present-f5f5f5?style=flat-square&logoColor=333"/>

RV32I core in SystemVerilog, being built stage by stage toward a 5-stage pipeline.

- Built and tested a 10-operation ALU, a 32x32 register file (x0 hardwired to zero), an immediate generator and a control decoder, each with a self-checking testbench
- Built a single-cycle core with instruction and data memory, branches, jumps and load/store, verified by running an assembled program with register and memory checks
- Wrote a Python assembler with pytest tests that generates the hex programs the core executes
- GitHub Actions CI runs every test on each push
- Next: pipeline registers, data forwarding, load-use stall, branch flush, and comparison against a reference RISC-V simulator

<img src="https://img.shields.io/badge/SystemVerilog-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Python-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Pytest-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GitHub%20Actions-f5f5f5?style=flat-square&logoColor=333"/>

---

## Machine Learning Projects

### **Customer Churn Intelligence Platform** &nbsp;<img src="https://img.shields.io/badge/July%202026-f5f5f5?style=flat-square&logoColor=333"/>

End-to-end churn prediction platform that goes beyond prediction to prescriptive retention strategy.

- Architected an end-to-end platform that predicts churn risk using **LightGBM** and **CatBoost**, generates **SHAP-based** explanations, and produces **LLM-driven** recommendations
- Used **SHAP** to identify the key reasons behind each customer's churn risk (e.g. drop in usage, inactivity, support complaints), making results understandable to non-technical users
- Created a simple dashboard/API using **FastAPI** and **Streamlit** to display churn predictions and suggested retention actions

<img src="https://img.shields.io/badge/Python-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/LightGBM-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/CatBoost-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/SHAP-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/FastAPI-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Streamlit-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Docker-f5f5f5?style=flat-square&logoColor=333"/>

---

### <a href="https://github.com/avanikumar/backbone-sycophancy-eval"><u>Backbone-Sycophancy Evaluation Toolkit</u></a> &nbsp;<img src="https://img.shields.io/badge/October%202026-f5f5f5?style=flat-square&logoColor=333"/>

Async Python CLI that measures how often LLMs abandon correct answers under user pushback; extends my earlier "are-you-sure" replication.

- Built an **async Python CLI** tracking **flip rate** and accuracy under leading and multi-turn challenges
- Implemented **disk-based response caching** keyed by model, prompt and parameters, **retry with exponential backoff**, and **concurrency limiting** to make experiments fast, cheap and reproducible
- Wrote **unit tests** with a mocked model provider and set up **GitHub Actions CI** to run them on every push
- Ran a 22-question pilot on **gpt-oss-20b**: 1 of 21 correct answers flipped under pushback at baseline vs 0 of 22 with a system-prompt mitigation (within noise); audited graded outputs by hand and fixed a grader bug

<img src="https://img.shields.io/badge/Python-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Asyncio-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/Pytest-f5f5f5?style=flat-square&logoColor=333"/> <img src="https://img.shields.io/badge/GitHub%20Actions-f5f5f5?style=flat-square&logoColor=333"/>

---

## Tech Stack

**Hardware and Verification**

<img src="https://img.shields.io/badge/SystemVerilog-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/Verilog-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/Icarus%20Verilog-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/GTKWave-4B5563?style=flat-square"/> <img src="https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white"/>

**Languages**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"/> <img src="https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white"/>

**ML / DL**

<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/> <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/> <img src="https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square"/> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square"/> <img src="https://img.shields.io/badge/SHAP-4C1D95?style=flat-square"/>

**Tools and Infrastructure**

<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white"/>

---

## Certifications

<img src="https://img.shields.io/badge/Microsoft%20Azure-Cloud%20%26%20AI%20Fundamentals-0089D6?style=flat-square&logo=microsoftazure&logoColor=white"/>

---

## Contact

<a href="mailto:avani.rkumar5@gmail.com"><img src="https://img.shields.io/badge/Email-avani.rkumar5%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"/></a> <a href="https://linkedin.com/in/avxnikumar"><img src="https://img.shields.io/badge/LinkedIn-avxnikumar-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>

---

<div align="center">

*B.Tech in Electronics and Communication Engineering | Gujarat Technological University | Batch of 2027*

</div>
