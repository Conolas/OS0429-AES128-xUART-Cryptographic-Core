# OS0429 — AES-128 × UART Cryptographic Core (SCL 0.8 µm CP8D)

Repository for **OS0429**, an **AES-128** encryption/decryption core integrated with a **redesigned UART** interface, submitted for MPW shuttle tape-out review on the **SCL 0.8 µm CP8D** process via NIELIT (`Revision 1`, submitted `2026-12-05`).

## Background & Evolution
1. **AES-128 Core (Team Mini-Project):** Built a complete AES-128 cryptographic core in Verilog HDL and verified it on FPGA using Xilinx Vivado and ILA (covering SubBytes/InvSubBytes, ShiftRows/InvShiftRows, MixColumns/InvMixColumns, and AddRoundKey).
2. **Solo Open-Source UART Experiment:** Built a separate UART flow using open-source RTL-to-GDSII tooling (`SKY130HD`), which hit issues during FPGA testing.
3. **UART Redesign, Integration & Tape-Out Sprint:** Redesigned the UART from scratch, integrated it with the AES-128 core, resolved physical verification issues, and completed sign-off and submission for **OS0429** on SCL 0.8 µm CP8D.

## Repository Contents
- `rtl/aes128/src/` & `rtl/aes128/tb/` — AES-128 RTL modules and testbenches
- `rtl/uart/src/` & `rtl/uart/tb/` — Redesigned UART RTL modules and testbenches
- `rtl/top/src/` & `rtl/top/tb/` — Top-level integration, pad-ring wrapper, and end-to-end testbenches
- `sim/` — Simulation scripts and test sequences
- `flow/` — Synthesis, physical design, and DRC/LVS/power-check scripts
- `signoff/OS0429_rev1_submitted/` — Sign-off summaries (`0` DRC markers, LVS match, 12-pad power trace, and GDSII byte size / MD5 / SHA256 records)
- `docs/` — Architecture, physical design notes, and post-submission STA / bring-up plans
- `media/` — Layout, silicon marker, routing, pad interface, and verification captures

## Key Specs & Sign-Off Status
- **Target Process & Die:** SCL 0.8 µm CP8D · `5 mm × 5 mm` layout · 12-pad I/O & power ring · `5 MHz` target clock
- **DRC (`cp8d_drc.drc v1.1`):** `0` markers (`PASS`)
- **LVS:** Netlists match (`PASS`)
- **Power Rail Connectivity:** All 12 checked pad instances verified (`VDD` / `GROUND` reachability confirmed)
- **Next Steps:** Complete local post-ECO parasitic/STA checks and prepare for silicon bring-up after review

## Contributors
- **AES-128 Team:** Kaushal Naik, Dipiksha Parab, Jaydev Rajpurohit, Vedam Panjikar
- **UART Redesign, Integration & Physical Design:** Jatin Hosmani (`Conolas`)
