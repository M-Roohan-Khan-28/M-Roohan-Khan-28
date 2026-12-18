<p align="center">
  <img src="assets/banner.svg" alt="M. Roohan Khan — RTL Design, Digital Verification and FPGA" width="100%">
</p>

<p align="center">
  <strong>Electronics Engineer · M.Engg. Candidate — Integrated Circuit Design, NED University</strong><br>
  <sub>Karachi, Pakistan · Open to freelance RTL and verification projects</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/m-rouhan-khan-mxr28/"><img src="https://img.shields.io/badge/LinkedIn-Connect-A78BFA?style=for-the-badge" alt="Connect on LinkedIn"></a>
  <a href="mailto:rouhan28may@gmail.com"><img src="https://img.shields.io/badge/Email-Let%27s_talk-F0B06A?style=for-the-badge" alt="Email Roohan"></a>
  <a href="https://github.com/M-Roohan-Khan-28?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Projects-42405A?style=for-the-badge" alt="Browse repositories"></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=M-Roohan-Khan-28&amp;label=Profile+views&amp;color=8b5cf6&amp;style=flat-square" alt="Third-party profile view counter">
</p>

## ABOUT ME

I am **M. Roohan Khan**, an Electronics Engineering graduate and **M.Engg. candidate in Electronic Engineering, specializing in Integrated Circuit Design at NED University of Engineering & Technology**.

I enjoy translating digital-system requirements into RTL, building testbenches, and investigating what the waveforms actually show. My work and project interests focus on **Verilog/SystemVerilog, digital interfaces, memory subsystems, FPGA development, and RISC-V-based systems**.

I am open to **freelance RTL development, simulation debugging, and self-checking testbench work** within a clearly agreed scope. I am also developing my depth in **UVM, SystemVerilog assertions, and coverage-driven verification**.

## ENGINEERING FOCUS

| RTL & digital systems | Verification & debugging | Development workflow |
| :--- | :--- | :--- |
| Verilog / SystemVerilog | Self-checking testbenches | Linux through WSL |
| FSMs, registers and memories | Directed and corner-case tests | Vim, Git and GitHub |
| APB, AHB-Lite and AXI4-Lite projects | Scoreboards and waveform analysis | Reproducible simulation scripts |
| FPGA and RISC-V learning projects | Building UVM / SVA / coverage skills | Specifications, logs and limitations |

## TOOLS & WORKSPACE

<img src="assets/toolkit.svg" alt="Workflow tools: Xcelium, Questa/ModelSim, Vivado, Quartus Prime, EDA Playground, Linux/WSL, Vim, Git, Python and C/C++" width="100%">

**Simulation and verification:** Cadence Xcelium, Questa / ModelSim, EDA Playground.  
**FPGA workflow:** AMD Vivado and Quartus Prime.  
**Programming and automation:** Python, C/C++, shell scripting, Linux / WSL, Vim, Git.

<sub>Tools are listed as part of my workspace and learning workflow. Each project documents the simulator actually used and its measured results.</sub>

## IMPLEMENTATION AND TRACE STUDIES

| Study | Measured result | Design trade-off |
| --- | --- | --- |
| [8-bit ALU on SKY130 and Cyclone IV E](https://github.com/M-Roohan-Khan-28/ALU-RTL-Verification/blob/d85fdd06a19603dbf79a3371f76c2c80b7b9904c/study/README.md) | 4.09% less mapped cell area and 116.2 ps more slow-corner slack after signal routing | The separate FPGA fit saved 9 logic elements but reduced setup margin by 203 ps. |
| [Two-way cache timing](https://github.com/M-Roohan-Khan-28/Two-Way-Cache-RTL/blob/f1fd3ce711c1e363ebd69d4be2ac4b1be613f824/study/TIMING.md) | With stronger drivers the valid-bit design used 18.56% less SKY130 cell area. Four mapped variants passed 1,639 checks each. | Invalidating an entry retains the old tag and data until overwritten. |
| [APB RAM reset and fanout](https://github.com/M-Roohan-Khan-28/APB-Interface-Verification/blob/74ceae3dd299c691373cdac82178e3e167556639/study/TIMING.md) | Both buffered designs met a 10 ns pre-layout target at three SKY130 corners. Valid-bit reset used 11.28% less cell area. | The smaller design retained old data and gave up 0.377 ns of worst setup margin. |
| [RV32I transaction accounting](https://github.com/M-Roohan-Khan-28/RV32I-AXI4-Lite-SoC/blob/2caeda7348ac34550b9d0a1dc37d7c26cf252775/tools/trace_review/README.md) | 105 CPU requests across 16 saved traces, with 99 terminal responses and 6 reset cancellations | Offline public-pin analysis checks ordering and stalls within a single-outstanding interface. |

These studies use specific libraries, timing assumptions and virtual FPGA pins. Physical signoff and board testing remain open.

## SELECTED WORK

| Project | What to explore |
| :--- | :--- |
| [RV32I-Subset SoC with AXI4-Lite SRAM](https://github.com/M-Roohan-Khan-28/RV32I-AXI4-Lite-SoC) | Bounded 31-instruction CPU/AXI4-Lite SRAM integration: deterministic UVM/SVA, independent retirement and transaction accounting; 25 required entries passed. Full ISA compliance remains unverified. |
| [AXI4 DMA Subsystem](https://github.com/M-Roohan-Khan-28/AXI4-DMA-Subsystem) | Bounded 64-bit DMA with independent AW/W ordering, byte-level checking and qualified faults; 47 required entries, including 68 functional scenarios. |
| [AMBA Protocol Verification](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification) | Shared portable and deterministic UVM/SVA environments, independent scoreboards, assertion qualification and reproducible evidence. Each milestone has its own tested locks. |
| [Two-Core Coherent Memory Milestone](https://github.com/M-Roohan-Khan-28/RV32I-Coherent-Memory-SoC) | Two-requester write-through word memory with peer invalidation, independent RAM/cache models and actual-core checks; 46 required entries. Full coherence and the inherited AXI SoC remain unverified. |
| [AXI4-Lite Master and Slave Memory Interface](https://github.com/M-Roohan-Khan-28/AXI4-Lite-Memory-Interface) | UVM initiator/slave, responder/master and existing integration targets; independent AW/W and CPU-to-bus accounting, assertions and 23 required substeps. |
| [APB RAM Interface and Verification](https://github.com/M-Roohan-Khan-28/APB-Interface-Verification) | 64-word RAM adapter in the shared deterministic APB UVM/SVA environment: 1,280 accepted transfers and 2,048 independent comparisons. |
| [APB RAM with Master and Slave Modports](https://github.com/M-Roohan-Khan-28/APB-Modports-Verification) | Four-word RAM with address-error checking in the same shared APB environment: 560 accepted transfers and 848 comparisons; shared controls are counted once. |
| [AHB-Lite RAM Interface and Directed Verification](https://github.com/M-Roohan-Khan-28/AHB-Lite-RAM-Interface) | Bounded 16-word RAM with pipelined address/data checks, two-cycle ERROR handling and qualified faults; 44 required entries, including 45 functional scenarios. |
| [Two-Way Set-Associative Cache RTL](https://github.com/M-Roohan-Khan-28/Two-Way-Cache-RTL) | Explicit-way two-way/four-set array with independent lookup, reset and duplicate-tag priority checks; 20 required entries and 79 scenarios. No refill or replacement engine. |
| [VGA Timing Controller with SRAM Framebuffer](https://github.com/M-Roohan-Khan-28/VGA-SRAM-Framebuffer) | Public-pin raster/framebuffer checking with measured waveforms and a simulation-reconstructed frame; 37 required entries, including 30 principal scenarios. No physical display result. |
| [8-Bit ALU RTL and Verification](https://github.com/M-Roohan-Khan-28/ALU-RTL-Verification) | WIDTH=8 deterministic UVM/SVA with exhaustive 524,288 input tuples, directed checks and qualified faults; 26 semantic entries. Coverage execution remains NOT RUN. |
| [Food Court Kiosk — final-year project](https://github.com/M-Roohan-Khan-28/foodcourt-kiosk-fyp) | My existing cloud-based kiosk project. |

<sub>The ALU, APB, AHB-Lite, cache, and VGA projects preserve source from the original HDL collection. The standalone AXI4-Lite interface was extracted from the RV32I-subset SoC. The DMA and coherent-memory projects retain their permitted upstream source history and attribution. Each repository records its source provenance, tested configuration, results, and limits.</sub>

**Accepted bounded milestones:** [Source locks, merged evidence and tested reproduction index](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/19d07d43a11b8ef6b00fc3a48691ee17138f22bf/docs/VERIFIED_MILESTONES.md). The later advanced milestones were executed individually; no new combined advanced aggregate is claimed. Functional coverage, constrained randomization and the original licence-blocked advanced ALU/APB environments remain **NOT RUN**.

**Historical locked 11-project aggregate:** [Published technical regression summary](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/73e948a3f9f200b590421afe5893d055a000d33b/reports/technical-release-2026-11-08/RELEASE_SUMMARY.md) records all 11 required project suites passing at the merged-main full-SHA locks in runner `9820035daf9a63f5bbf4fa14c2621a65a746cd85`. The two original advanced ALU and APB environments remain **NOT RUN** because the required `svverification` licence is unavailable. These bounded simulation results do not establish complete protocol or ISA verification, coverage closure, synthesis, timing, FPGA, or hardware operation.

## CURRENT DIRECTION

I am comparing implementation choices against measured area, timing and verification results. My next verification goals are licensed functional coverage, constrained randomization and broader protocol and ISA checks.

## GITHUB ACTIVITY

<img src="assets/activity.svg" alt="GitHub-recorded contributions, public original repositories and followers; generated by GitHub Actions" width="100%">

<sub>Activity cards use GitHub data. Monthly contribution totals are not monthly profile views and are not measures of engineering proficiency.</sub>

## CONTRIBUTION SNAKE

<img src="assets/contribution-snake.svg" alt="Snake animation generated from my actual GitHub contribution calendar" width="100%">

<sub>Animation: [Platane/snk](https://github.com/Platane/snk). The view badge is a separate third-party counter, not GitHub's official unique-visitor analytics.</sub>

## LET'S CONNECT

For scoped RTL development, testbench work, debugging, or collaboration, reach me through **[LinkedIn](https://www.linkedin.com/in/m-rouhan-khan-mxr28/)** or **[email](mailto:rouhan28may@gmail.com)**. A useful starting brief includes the interface specification, expected behaviour, target simulator, and acceptance tests.

---

<p align="center"><em>Define the behaviour. Build the design. Check the evidence.</em></p>
