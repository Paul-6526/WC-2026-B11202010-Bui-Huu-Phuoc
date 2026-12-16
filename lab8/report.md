# Lab 8: Channel Models and KPM Observation

## 1. Lab Overview & Environment Setup
Building on the gNB–Near-RT RIC–KPM xApp pipeline from Lab 7 (OAI `v2.4.0` RFsimulator gNB, OAI NR UE, FlexRIC Near-RT RIC, and `oai-cn5g` Docker Core with `PLMN = 001/01`, `TAC = 1`), this lab enables OAI's built-in **RFsimulator channel models (`chanmod`)** and **telnet server (`telnetsrv`)**. By dynamically adjusting `noise_power_dB` via telnet in real time, we compare KPM telemetry and PHY/MAC behavior under **good channel conditions (`-60 dB`)** versus **degraded downlink channel conditions (`-5 dB`)**, demonstrating which metrics reflect channel degradation and why PRB utilization alone cannot explain throughput drops.

**Session Artifacts (`~/openairinterface5g-v2.4.0/lab8-artifacts/`):**
- `ric.log`: Near-RT RIC startup and E2 Setup handshake (`Node ID 3584`, `RAN Function ID 2 = ORAN-E2SM-KPM`).
- `gnb.log`: gNB E2 Agent, `chanmod`, telnet server (`port 9090`), and DL/UL MAC/PHY statistics.
- `ue.log`: UE PDU session establishment (`oaitun_ue1`, `10.0.0.2/24`), telnet server (`port 9091`), and PHY/HARQ statistics.
- `xapp-kpm-good.log`: 40-second KPM monitoring run (`XAPP_DURATION=40`) under good channel conditions (`noise_power_dB = -60`).
- `xapp-kpm-bad.log`: 30-second KPM monitoring run (`XAPP_DURATION=30`) under bad downlink channel conditions (`noise_power_dB = -5`).

**Key Addresses Used During Measurement:**
```text
External DN IP (oai-ext-dn) = 192.168.70.135
UE IP (oaitun_ue1)          = 10.0.0.2
gNB Telnet Server           = 127.0.0.1:9090
UE Telnet Server            = 127.0.0.1:9091
```

---

## 2. Task 1: Confirm the Channel Models Are Active (15 points)

Commands executed on Terminal E:
```bash
telnet 127.0.0.1 9090
# Inside softmodem_gnb>:
channelmod modify 1 noise_power_dB -60
channelmod show current

telnet 127.0.0.1 9091
# Inside softmodem_5Gue>:
channelmod modify 0 noise_power_dB -60
channelmod show current
```

**Recorded Fields:**
```text
Model index in use by the gNB (port 9090, owner = rfsimulator) = 1
Model name = rfsimu_channel_ue0
Current noise_power_dB = -60.000000

Model index in use by the UE (port 9091, owner = rfsimulator) = 0
Model name = rfsimu_channel_enB0
Current noise_power_dB = -60.000000
```

**Screenshots:**
- **gNB `channelmod show current` (port 9090):**
  <img width="1810" height="1700" alt="Screenshot 2026-12-16 090553" src="https://github.com/user-attachments/assets/e9187d8c-ef17-4a26-8136-c064ef4e8ecd" />

- **UE `channelmod show current` (port 9091):**
  <img width="1954" height="1528" alt="Screenshot 2026-12-16 091308" src="https://github.com/user-attachments/assets/20065a2e-c03c-4eee-b71b-1e40a5fb44e0" />

- **Short Answer (How channel models are applied to uplink and downlink):**
  Although both the gNB and UE load the same `channelmod_rfsimu.conf` defining both `rfsimu_channel_enB0` and `rfsimu_channel_ue0`, each node only binds `model owner: rfsimulator` to the model corresponding to its **receiver** direction. The **gNB (port 9090)** receives uplink signals from the UE, so it activates **model 1 (`rfsimu_channel_ue0`)** (`owner: rfsimulator`) while model 0 stays `not set`. Conversely, the **UE (port 9091)** receives downlink signals from the gNB, so it activates **model 0 (`rfsimu_channel_enB0`)** (`owner: rfsimulator`) while model 1 stays `not set`. This confirms that OAI `rfsimulator` applies channel impairments independently per transmission direction on the receiving side.

---

## 3. Task 2: Good-Channel KPM Evidence (20 points)

### Measurement Execution (`noise_power_dB = -60`)
- **Terminal D (`xapp_kpm_moni`):** Ran `XAPP_DURATION=40` saving to `lab8-artifacts/xapp-kpm-good.log`.
- **Terminal E (`iperf3` DL):** Executed `iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 25` starting ~8 seconds after xApp startup.
- **`iperf3` Summary:** `20.3 Mbits/sec` (sender, `60.6 MBytes`, `1` retry) / **`19.4 Mbits/sec`** (receiver, `57.8 MBytes`, steady mid-run intervals at `24.0–25.2 Mbits/sec`).

**Recorded Fields (Steady-State Sample #29 & PHY/MAC Logs):**
```text
SINR / PHY signal metric in logs = 51 dB/RE RSRP (ue.log line 102) / 51.0 dB SNR (gnb.log) / 0 DL HARQ retx (DL harq: 75/0)
Peak DRB.UEThpDl received by KPM during this period = 25640.62 [kbps]
Corresponding RRU.PrbTotDl = 73 [%]
Corresponding DRB.RlcSduDelayDl = 460813.74 [μs]
```
*(Note: In OAI `v2.4.0`, `ue.log` records received PHY signal level at PBCH synchronization as `pbch rx ok. rsrp:51 dB/RE` along with zero-retransmission DL HARQ stats `DL harq: 75/0`, while `gnb.log` reports `SNR 51.0 dB` and `BLER 0.00000`.)*

**Screenshots:**
- **Selected Good-Channel KPM Report (`xapp-kpm-good.log`, Sample #29):**
  <img width="1438" height="440" alt="Screenshot 2026-12-16 093152" src="https://github.com/user-attachments/assets/7b538c19-8af4-4a7d-870a-fa123eca0c4b" />

- **Good-Channel PHY / HARQ Log (`ue.log` & `gnb.log`):**
  <img width="2134" height="452" alt="Screenshot 2026-12-16 093315" src="https://github.com/user-attachments/assets/bcd76ce3-88d0-441e-97fb-5fab3ef8bb07" />

- **Good-Channel `iperf3` Downlink Summary (`19.4 Mbits/sec`):**
  <img width="2504" height="1650" alt="Screenshot 2026-12-16 092655" src="https://github.com/user-attachments/assets/89606ffb-87b7-45d9-a413-105939dbc6f4" />

- **Short Answer:**
  With `noise_power_dB = -60` and a strong received signal (`51 dB/RE` RSRP, `51.0 dB` SNR, `0.00000` BLER, and zero DL HARQ retransmissions), we expect a clean, nearly noise-free downlink channel capable of sustaining high-order modulation and high spectral efficiency. This expectation is completely consistent with the KPM and `iperf3` measurements: KPM reports a peak downlink throughput of **`25,640.62 kbps` (~25.64 Mbps)** at **`73%` downlink PRB utilization** (`RRU.PrbTotDl`), matching the steady `24–25 Mbps` interval throughput observed in `iperf3`.

---

## 4. Task 3: Bad-Channel KPM Evidence and Comparison (30 points)

### Channel Degradation & Measurement (`noise_power_dB = -5`)
- **Telnet Degradation (UE side only, port 9091):** Executed `channelmod modify 0 noise_power_dB -5` (leaving gNB uplink noise at `-60 dB`).
- **Terminal D & E:** Ran `XAPP_DURATION=30` (`xapp-kpm-bad.log`) with `iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 15`.
- **`iperf3` Summary:** Downlink throughput dropped from `19.4 Mbits/sec` to **`7.41 Mbits/sec`** (receiver, `13.2 MBytes`; sender `8.70 Mbits/sec`).

### Basic Comparison Table (14 points)

| Metric | Good channel (Task 2) | Bad channel |
| :--- | :--- | :--- |
| `noise_power_dB` set via telnet | `-60` | `-5` |
| SINR / PHY quality in logs | `51 dB/RE` RSRP / `51.0 dB` SNR (`DL harq: 75/0`, 0 retx) | Degraded DL link (`DL harq: 24954/409`, 409 DL HARQ retx) |
| Peak `DRB.UEThpDl` | `25640.62 [kbps]` | `9603.32 [kbps]` *(mid-run steady: `9527.59 [kbps]`)* |
| `RRU.PrbTotDl` | `73 [%]` | `69 [%]` *(mid-run steady: `73 [%]`)* |
| `DRB.RlcSduDelayDl` | `460813.74 [μs]` | `1242182.68 [μs]` *(mid-run steady: `489132.92 [μs]`)* |

**Screenshots:**
- **Bad-Channel Telnet (`127.0.0.1:9091` — `noise_power_dB = -5`):**
  <img width="2876" height="1336" alt="Screenshot 2026-12-16 092012" src="https://github.com/user-attachments/assets/a3ed7b1a-ba80-4d2b-943b-5723fd94d2b7" />

- **Bad-Channel KPM Report (`xapp-kpm-bad.log`):**
  <img width="1682" height="1662" alt="Screenshot 2026-12-16 092032" src="https://github.com/user-attachments/assets/34e04ebd-c643-4aa9-9d66-d39088df7c11" />

- **Bad-Channel `iperf3` Downlink Summary (`7.41 Mbits/sec`):**
  <img width="1854" height="1222" alt="Screenshot 2026-12-16 092022" src="https://github.com/user-attachments/assets/602eb688-7beb-4f63-9573-1c905477f533" />

- **Bad-Channel PHY / HARQ Log (`ue.log` & `gnb.log`):**
  <img width="2034" height="446" alt="Screenshot 2026-12-16 093328" src="https://github.com/user-attachments/assets/314a50c6-0e49-4811-9ebe-8a6a6cd68060" />

### Shift in the MCS Distribution & PHY/MAC Evidence (16 points)

*(Version Note: In OAI `v2.4.0`, `xapp_kpm_moni` subscribes to UE-level KPM metrics `DRB.*` and `RRU.*` and does not emit cell-level `CARR.PDSCHMCSDist` histograms. Equivalent MAC/PHY link-adaptation and retransmission counters are captured directly in `gnb.log` (`dlsch_rounds`) and `ue.log` (`DL harq`).)*

**Recorded Comparison:**
```text
Good channel: dominant scheduling / HARQ state = High-efficiency DL transmission, 0 retransmissions (DL harq: 75/0, dlsch_rounds 199/0/0/0)
Bad channel: dominant scheduling / HARQ state = Downshifted link adaptation with heavy HARQ retransmissions (DL harq: 24954/409, dlsch_rounds 24954/409/3/0)
Counters increasing >10x under bad channel: DL HARQ round-2 retransmissions jumped from 0 to 409 (and round-3 from 0 to 3), while peak throughput dropped by 62.5% despite maintaining 73% PRB utilization.
```

**Screenshot (Side-by-side Good vs. Bad PHY/HARQ & MCS comparison):**
<img width="2590" height="1268" alt="Screenshot 2026-12-16 093422" src="https://github.com/user-attachments/assets/533e1fba-bb04-4c4d-993f-f9b98b40aced" />
- **Short Answer:**
  Because cumulative counters (such as MCS histograms or total HARQ rounds) accumulate from gNB/RIC startup and never reset between runs, the single largest cumulative bin often remains dominated by earlier baseline traffic and may not change under a shorter bad-channel run. Looking only at the largest cumulative bin therefore hides channel degradation. The actual evidence of degradation is found in:
  1. **The ~63% drop in `DRB.UEThpDl` (`25,640.62 kbps` → `9,527.59–9,603.32 kbps`) while `RRU.PrbTotDl` stays pinned at `69%–73%`**, proving lower spectral efficiency (lower-order MCS selection per PRB).
  2. **The surge in `DRB.RlcSduDelayDl` (up to `1,242,182.68 μs`) and MAC DL HARQ retransmissions (`409` round-2 and `3` round-3 retransmissions in `dlsch_rounds 24954/409/3/0`)**, reflecting frequent decoding errors under `-5 dB` noise.

---

## 5. Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop (20 points)

### Calculations (Steady-State Mid-Run at 73% PRB Utilization)
```text
Good channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 25640.62 ÷ 73 = 351.24 kbps per 1% PRB utilization
Bad channel:  DRB.UEThpDl ÷ RRU.PrbTotDl = 9527.59 ÷ 73  = 130.51 kbps per 1% PRB utilization (peak: 9603.32 ÷ 69 = 139.18 kbps per 1% PRB)
Ratio (good ÷ bad) ≈ 2.69 times (351.24 ÷ 130.51 ≈ 2.69x)
```

### Short Answers
1. **Incorrect conclusion from `RRU.PrbTotDl` alone:** Looking solely at `RRU.PrbTotDl` (`73%` in both runs), an observer would falsely conclude that the radio link is performing identically and delivering the same capacity in both experiments, because the scheduler is allocating almost the exact same fraction of time-frequency resource blocks.
2. **Fields containing the distinguishing evidence:** **`DRB.UEThpDl`** (which drops by ~63% from `25,640.62 kbps` to `9,527.59 kbps`), **`DRB.RlcSduDelayDl`** (which spikes to `1.24 s`), and the lower-layer link adaptation / HARQ metrics (**`DL harq` retransmissions** and **MCS/code rate**), which directly capture the reduction in useful bits carried per PRB.
3. **Lab 7 conclusion reinforced here:** **A single KPM counter defines a strict evidence boundary and cannot be interpreted in isolation.** Extending Lab 7's evidence-boundary principle, `RRU.PrbTotDl` only measures *resource occupancy* (how many PRBs were scheduled), not *spectral efficiency* (how many payload bits each PRB successfully delivered).

---

## 6. Task 5: What This Experiment Demonstrates, and What It Does Not (15 points)

### Evidence Table

| Statement | Supported by this experiment? | Your evidence |
| :--- | :---: | :--- |
| **Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE** | **Yes** | Changing UE `model 0` (`rfsimu_channel_enB0`) `noise_power_dB` from `-60` to `-5` via telnet (`127.0.0.1:9091`) reduced steady-state `DRB.UEThpDl` from `25640.62 kbps` to `9527.59 kbps` (`iperf3` receiver dropped from `19.4 Mbps` to `7.41 Mbps`) and triggered `409` DL HARQ retransmissions. |
| **This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput** | **No** | The simulator uses an idealized static AWGN channel (`type AWGN`, `taps: 1`, `max Doppler: 0.000000`) with synthetic TCP traffic; real-world throughput depends on RF hardware, external interference, traffic burstiness, and vendor-specific link-adaptation algorithms. |
| **`RRU.PrbTotDl` alone can determine whether channel quality is good or bad** | **No** | `RRU.PrbTotDl` stayed at `73%` during both the `-60 dB` good-channel run (`25640.62 kbps`) and the `-5 dB` bad-channel run (`9527.59 kbps`), showing identical PRB occupancy despite a `2.69x` difference in throughput. |
| **This AWGN channel model simulates real-world multipath fading** | **No** | `channelmod show current` explicitly confirms `type AWGN`, `taps: 1`, `Max path delay: 0.000000`, `ricean fact.: 0.000000`, and `max Doppler: 0.000000` (single-tap additive white Gaussian noise with no multipath delay spread or Doppler fading). |

### Short Answer (`channelmod modify` Help Text)

**Screenshot (`channelmod help`):**
<img width="2662" height="274" alt="Screenshot 2026-12-16 093341" src="https://github.com/user-attachments/assets/a4c05848-0f4c-496d-b195-d31e4391bea2" />

- **Other modifiable parameter names besides `noise_power_dB`:**
  `riceanf`, `aoa`, `randaoa`, `ploss`, `offset`, and `forgetf`.
- **Why they were not used in this experiment:**
  This experiment isolates the effect of **Signal-to-Noise Ratio (SNR)** degradation under a controlled single-tap **AWGN** channel (`taps: 1`). Modifying `noise_power_dB` alone cleanly varies the noise floor while holding path loss (`ploss`), spatial arrival angles (`aoa`/`randaoa`), and fading statistics (`riceanf`) constant, ensuring that all observed changes in KPM throughput, RLC delay, and HARQ/MCS behavior can be attributed unambiguously to downlink SNR degradation.
