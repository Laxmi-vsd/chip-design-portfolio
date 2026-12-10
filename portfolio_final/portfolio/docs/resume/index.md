axmidhar Barik

Ph.D. Researcher, VLSI Physical Design — IIT Bhubaneswar

📧 bariklaxmidhar81446@gmail.com · 📱 +91-9937876586 🔗 LinkedIn · 💻 GitHub

About Me

I am a Ph.D. researcher at IIT Bhubaneswar working on physical design for monolithic 3D CFET (Complementary FET) ICs. My research spans Design-Technology Co-Optimization (DTCO), from device-level modeling with BSIM-CMG and Sentaurus TCAD, through PDK and standard-cell development, to RTL-to-GDSII implementation and sign-off.

I have hands-on experience with Cadence Innovus, Genus, Synopsys PrimeTime, Fusion Compiler and OpenROAD, including a full physical implementation of a SHA256 core on a modified ASAP7 7nm technology.

🔍 Currently seeking industry research collaborations and research internships in 2.5D/3D IC integration, advanced packaging, and physical design automation.

🆕 Recent Updates
2026 — Paper published in Scientific Reports: "High-performance AlN/β-Ga₂O₃ MOSHEMT biosensor: Next-generation biomolecular sensing" (doi:10.1038/s41598-026-66206-9).
2026 — Started Ph.D. in VLSI Physical Design at IIT Bhubaneswar.
CFET PDK progress — Authored CDL netlists for 35 CFET standard cells (stacked BSIM-CMG nFET + pFET topology) and patched the ASAP7 Virtuoso tech file with 8 inter-tier via definitions and DRC spacing rules across 14 CFET-specific layers — an estimated 30–35% of a complete CFET PDK.
Physical design — Completed full RTL-to-GDSII implementation of a SHA256 core on modified ASAP7 7nm in Cadence Innovus, with post-route SPEF-based sign-off STA in Synopsys PrimeTime.
Tool exploration — Installed and evaluated SMTCell 2.0 (UCSD, CP-SAT solver) for automated CFET standard-cell layout generation.
🔬 Ph.D. Research — PDK Development for Sub-2 nm CFET Technology

IIT Bhubaneswar · 2026 – Present

Developing an open-source RTL-to-GDSII flow for monolithic 3D CFET ICs using OpenROAD, addressing the "true 3D place-and-route" gap identified as future work in recent hybrid-bonding literature (RosettaStone 2.0, ISPD 2026).
Building a TCAD-correlated CFET PDK, targeting Liberty (.db) characterization via Cadence Liberate and Synopsys lc_shell.
Generated Sentaurus TCAD simulation decks (SDE geometry, SDevice electrothermal physics, material parameters) for monolithic 3D CFET devices, following Jang et al. (IEEE Access 2021), with Python post-processing.
Evaluated COMSOL for CFET electrothermal/mechanical simulation and generated BSIM-CMG 110.0 model cards for 7nm-class nanosheet/GAA transistors.
Investigating CFET-specific physical verification as a thesis novelty, positioned against FinFET-only tools such as PROBE3.0.
🛠️ Physical Implementation Projects
SHA256 — RTL-to-GDSII on Modified ASAP7 7nm

Cadence Genus · Cadence Innovus · Synopsys PrimeTime

Full flow: floorplanning, power planning, placement, CTS and routing.
Hierarchical PDN: M6/M7 rings, M3/M4 stripes, M1 rails, plus tap-cell insertion.
Debugged post-route DRC violations and ran sign-off STA in PrimeTime using post-route SPEF, analysing setup/hold closure.
Post-route layout (Innovus)	Density map (Innovus)
SHA256 post-route layout in Cadence Innovus	SHA256 placement density map in Cadence Innovus
Routed SHA256 core with clock net highlighted	Density map across the core (values ≈ 0.75–0.97)
Open-Source & Commercial Flow Exposure

OpenROAD (ORFS) · Synopsys Fusion Compiler · ICC2

Ran a 32-bit Vedic multiplier through the OpenROAD (ORFS) flow on Nangate45.
Ran Fusion Compiler synthesis (fc_shell) for an AES cipher and a RISC-V SoC (VSDBabySoC), including NDM creation and TLUPlus parasitic setup.
Reviewed ICC2 reference-methodology flows and PROBE-format interconnect tech files for ASAP7.

Routed design in Synopsys Fusion Compiler Routing stage in Synopsys Fusion Compiler.

🧰 Technical Skills
Area	Tools / Skills
Physical Design & Sign-off	Cadence Innovus, Cadence Genus, Synopsys PrimeTime, Synopsys Fusion Compiler, ICC2, OpenROAD (ORFS)
Device & TCAD Modeling	BSIM-CMG, Sentaurus TCAD (SDE, SDevice), COMSOL
PDK & Standard Cells	Cadence Virtuoso, CDL netlisting, Cadence Liberate, Synopsys lc_shell, ASAP7, DRC/LVS
Verification & Scripting	SystemVerilog, UVM, Python
Research Domains	2.5D/3D IC Integration, DTCO, CFET PDK Development, Physical Design Automation, Advanced Packaging
🎓 Education
Ph.D., VLSI Physical Design — IIT Bhubaneswar, Odisha (2026 – Present)
M.Tech, VLSI Design & Embedded Systems — NIT Raipur, Chhattisgarh (2023 – 2025) · CGPA: 9.3
B.Tech, Electrical & Electronics Engineering — BPUT, Odisha (2018 – 2022) · CGPA: 9.04

Prior research (M.Tech): TCAD simulation and analytical capacitance modeling of AlN/β-Ga₂O₃ and GaN MOSHEMT biosensors, with ML integration for detection sensitivity.

📄 Publications
S. Samal, L. Barik, R. Kumar, et al., "High-performance AlN/β-Ga₂O₃ MOSHEMT biosensor: Next-generation biomolecular sensing," Scientific Reports, 2026. doi:10.1038/s41598-026-66206-9
S. Samal, L. Barik, A. Kumar, and G. P. Mishra, "GaN Heterostructure-Based MOSHEMT with an Embedded Cavity for Neutral Biomolecule Detection," in 2025 Devices for Integrated Circuit (DevIC), IEEE, Apr. 2025, pp. 380–384.
🏆 Achievements
GATE 2023 (EE) — Qualified, AIR 3193
GATE 2024 (EE) — Qualified, AIR 6005
INUP-i2i 18th User Awareness Workshop, Device Fabrication & Characterization Facility, IIT Delhi (Dec 2024)
📬 Contact

Open to research collaborations and internships in 3D IC, advanced packaging and physical design automation. Reach me at bariklaxmidhar81446@gmail.com or on LinkedIn.
