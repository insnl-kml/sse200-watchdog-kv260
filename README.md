# ARM AMBA APB Watchdog Porting (SSE-200 / Kria KV260)

Porting, simulasi, dan verifikasi periferal **AMBA APB Watchdog** (Secure & S32K) dari platform Cortex-M3 (`ARDUNESIA` / CMSDK) ke subsistem **ARM CoreLink SSE-200** (Cortex-M33) pada papan FPGA **Kria KV260**.

## Verification Flow
1. **Baseline (`ARDUNESIA`):** Membangun referensi *waveform* dan *transcript* awal dari `watchdog_demo`.
2. **Adaptation (`SSE200_sim`):** Menyesuaikan testbench untuk *Secure Watchdog* dan *S32K Watchdog*, mendaftarkan `NMI_Handler` untuk mencegah *wait loop*, membersihkan register *reset syndrome/info*, serta menghasilkan file `.mem`.
3. **FPGA Validation (`SSE200_FPGA`):** Simulasi *behavioral* di Vivado (dengan tambahan `cmsdk_uart_capture.v` untuk menangkap output UART), generasi *bitstream*, dan flashing `.elf` melalui OpenOCD pada Kria KV260.

## Tools & Hardware
- **Hardware:** AMD/Xilinx Kria KV260 FPGA
- **HDL & Simulation:** Verilog HDL, Vivado, QuestaSim/ModelSim
- **Firmware & Debug:** C, ARM Cortex-M33, OpenOCD

## Key Screenshots
*<img width="1216" height="729" alt="Screenshot 2026-11-26 112001" src="https://github.com/user-attachments/assets/ca9b0220-8776-47e5-8b36-bc21ba09fa94" />*
*<img width="1244" height="550" alt="Screenshot 2026-12-14 121212" src="https://github.com/user-attachments/assets/aa708298-b719-45c6-9438-cefd67ea1ab1" />*
