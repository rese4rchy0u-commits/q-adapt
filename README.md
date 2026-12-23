# Q-Adapt: Sub-Second Quantum-Safe Micro-Reboot & PUF-Anchored Measured Boot for ECUs (`q-adapt`)

Flagship research, experiment, and product repository orchestrated externally by `agent-ops`.

- **Objective:** `q-adapt`
- **Target Venues:** IEEE RTSS / ACM CCS / NDSS / IEEE TIFS
- **Hardware Target:** `teensy41-pmu`
- **Default Compute Target:** `ubuntu-lab`

## Structure
- `repo_manifest.yaml` — Declarative contract read by `agent-ops` (`merge_gate.py`, `deliverables.py`).
- `specs/` — Approved `SPEC.md`, `tasks.json` DAGs, and locked `falsification_rules.json`.
- `src/` — Product & core mechanism implementation.
- `experiments/` — `harness.yaml`, `hil_requirements.yaml`, SOTA baselines, adaptive adversary probes, and ablations.
- `firmware/teensy41/` — Bare-metal ARM Cortex-M7 DWT/PMU firmware (for Teensy 4.1 HIL targets).
- `tests/` — Unit/integration suites (`tests/locked/` is immutable to worker branches).
- `paper/` — LaTeX manuscript importing `paper/generated/metrics_macros.tex` compiled strictly from `results.json`.

## Hardware-in-the-Loop (HIL) Setup (`L3-TEENSY41-PMU`)

`q-adapt` validates **sub-second quantum-safe warm micro-reboot (< 500 ms p99.9)** and **NIST FIPS 203/204 (ML-KEM / ML-DSA) + SRAM-PUF measured boot** on real ARM Cortex-M7 silicon.

### Required & Optional Bench Hardware
| Component | Requirement | Purpose |
| :--- | :--- | :--- |
| **Teensy 4.1** (NXP i.MX RT1062, Cortex-M7 @ 600 MHz, 1 MB RAM, 8 MB QSPI Flash) | **Required** | Real `ARM_DWT_CYCCNT`, `DWT_CPICNT`, `DWT_EXCCNT`, `DWT_LSUCNT`, `DWT_FOLDCNT` counters & SRAM-PUF boot timing |
| Data-capable Micro-USB cable -> `ubuntu-lab` (`/dev/ttyACM*`) | **Required** | Headless flashing (`pio` / `teensy_loader_cli`) & newline-delimited JSON telemetry capture |
| **TCAN1042 / MCP2518FD** CAN-FD transceiver + 120 Ω bus + USB-CAN-FD (`can0`) | Optional (recommended for T8 OTA ISO-TP) | Benchmarks fragmented ML-KEM-768 OTA key exchange at 500 kbps / 2 Mbps CAN-FD |
| ARMv8 Cortex-A board (RPi4 / NXP i.MX8) + SPI TPM 2.0 | Optional (T7 OP-TEE/dm-verity extension) | Validates TrustZone TF-A + OP-TEE warm micro-reboot with preserved PCR state |

### Wiring & Firmware Rules
- Connect Teensy 4.1 directly to a USB port on `ubuntu-lab` (avoid unpowered hubs).
- Optional CAN-FD OTA wiring: Teensy 4.1 FlexCAN3 `Pin 31 (CTX3)` -> Transceiver `TXD`, `Pin 30 (CRX3)` -> `RXD`, `3.3V` + `GND`, and `120 Ω` termination across `CANH`/`CANL`.
- Place `pqm4` / NTT hot loops in `FASTRUN` (ITCM) and static buffers in `DTCM`; place firmware under `firmware/teensy41/`.

### Host Setup on `ubuntu-lab` (Teensy 4.1 Toolchain & Permissions)
```bash
ssh ubuntu-lab '
  sudo apt-get update && sudo apt-get install -y \
    gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi \
    libusb-dev git make gcc pipx can-utils iproute2 python3-serial
  pipx install platformio
  git clone https://github.com/PaulStoffregen/teensy_loader_cli /tmp/teensy_loader_cli || true
  make -C /tmp/teensy_loader_cli && sudo install -m 755 /tmp/teensy_loader_cli/teensy_loader_cli /usr/local/bin/
  curl -fsSL https://www.pjrc.com/teensy/00-teensy.rules | sudo tee /etc/udev/rules.d/00-teensy.rules >/dev/null
  sudo udevadm control --reload-rules && sudo udevadm trigger
  sudo usermod -aG dialout,plugdev $USER
'
```
*(Re-open SSH or reboot `ubuntu-lab` after `usermod` so the `dialout` group takes effect.)*

### Preflight, Execution & Missing-Setup Diagnostics
Run deterministic HIL preflight from `agent-ops` before dispatching silicon measurements:
```bash
./scripts/agentops.sh cli hil preflight --repo q-adapt
./scripts/agentops.sh cli hil run --repo q-adapt --trials 1000
```

- **Logs:** Every preflight check appends structured entries to `agent-ops/logs/hil_preflight.log` and writes `hil-preflight.json` + `hil-preflight.log` inside the run artifact directory.
- **Missing Setup Behavior (Fail-Closed, Zero Fabrication):** If any required check fails, `hil preflight` / `hil run` logs `[HIL-PREFLIGHT] [MISSING][REQUIRED] <check_id>` with detected host state and copy-paste remediation commands, and exits **`11` (`AWAITING_HIL_SETUP`)** without fabricating `L3-TEENSY41-PMU` silicon numbers.
