# Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Overview & Environment Setup
This lab introduces the O-RAN control plane on top of an existing 5G SA RAN/Core deployment (OAI RFsimulator gNB, OAI NR UE, and `oai-cn5g`) using **FlexRIC** as the Near-Real-Time RAN Intelligent Controller (**Near-RT RIC**). The Near-RT RIC acts as an out-of-band observer connected to the gNB over the **E2 interface** (`127.0.0.1:36421`), while xApps connect to the RIC over the **E42 interface** (`127.0.0.1:36422`) to collect periodic 3GPP KPM telemetry without altering the user-plane data path or gNB MAC scheduler.

**Session Artifacts (`~/openairinterface5g-v2.4.0/lab7-artifacts/`):**
* `ric.log`: Near-RT RIC E2AP/E42AP startup, E2 Setup reception, and accepted RAN Functions.
* `gnb.log`: gNB NGAP registration, E2 Agent initialization, and E2 Setup / Subscription exchanges.
* `xapp-hw.log`: Hello World xApp (`xapp_hw`) E42 Setup and E2 Node discovery output.
* `xapp-kpm.log`: KPM monitoring xApp (`xapp_kpm_moni`) subscription and 100-second periodic KPI reports.

---

## 2. Task 1: E2 Setup and gNB Identity (25 points)

### Step 1: Read the configured identity (8 points)

Command executed:
```bash
cd ~/openairinterface5g-v2.4.0
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

**Configured Identity Table:**
```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208 (line 18 in config file; overridden to 001 at runtime to match 5GC)    MNC = 99 (line 18 in config file; overridden to 01 at runtime)
Near-RT RIC IP = 127.0.0.1 (line 245)
SM library path = /usr/local/lib/flexric/ (line 246)
```

**Hexadecimal-to-Decimal Conversion:**
```bash
$ printf '%d\n' 0xe00
3584
```
```text
gNB_ID in decimal = 3584
```

<img width="2490" height="190" alt="Screenshot 2026-12-09 094408" src="https://github.com/user-attachments/assets/caaa765b-f59d-44af-a99e-15fd036f5386" />

* **Explanation (How hexadecimal `gNB_ID` and decimal RIC `Node ID` identify the same gNB):**
  `0xe00` in base-16 and `3584` in base-10 represent the exact same integer ($14 \times 16^2 = 3584$). When the gNB starts, its E2 Agent reads `gNB_ID = 0xe00` (line 9 of the configuration file) and encodes it into the 3GPP Global gNB ID field of the `E2 SETUP-REQUEST` message. Upon decoding that ASN.1 message, the Near-RT RIC prints the node identifier in base-10 (`Node ID 3584`), proving both sides refer to the exact same gNB instance.

---

### Step 2: gNB-side evidence (8 points)

Command executed:
```bash
cd ~/openairinterface5g-v2.4.0
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log | head -n 14
```

**Recorded Fields (`gnb.log`):**
```text
E2 Agent initialization: RIC address and port = 127.0.0.1, PORT = 36421 (line 99)
Line showing E2 SETUP-REQUEST tx = line 110
Line showing E2 SETUP RESPONSE rx = line 111
```

<img width="2548" height="656" alt="Screenshot 2026-12-09 094656" src="https://github.com/user-attachments/assets/9e3ba310-f661-4638-950b-bb77917f9adc" />

* **Explanation (Meaning of `tx` and `rx` from the gNB's point of view):**
  From the gNB E2 Agent's perspective, **`tx`** (transmit, line 110) means the gNB sent an outgoing `E2 SETUP-REQUEST` over SCTP to the Near-RT RIC (`127.0.0.1:36421`) to register itself and advertise its loaded Service Models (lines 101–108). **`rx`** (receive, line 111) means the gNB received the incoming `E2 SETUP RESPONSE` reply from the Near-RT RIC confirming that the registration and advertised RAN Functions were accepted.

---

### Step 3: RIC-side evidence and why both sides are needed (9 points)

Command executed:
```bash
cd ~/openairinterface5g-v2.4.0
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

**Recorded Fields (`ric.log`):**
```text
RIC E2 SETUP-REQUEST rx = line 27 (initial setup on line 16)
PLMN reported by the RIC = PLMN 1. 1 (MCC = 1, MNC = 1)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = RAN function ID 2 with def = ORAN-E2SM-KPM (line 28)
```

<img width="2878" height="1690" alt="Screenshot 2026-12-09 093044" src="https://github.com/user-attachments/assets/08f2ab83-e165-4b18-b461-afab6191b823" />

**E2 Setup Handshake Verification Table:**

| E2 Setup event | Which log proves it | What it establishes |
| :--- | :--- | :--- |
| gNB transmits E2 Setup Request | `gnb.log` (line `110`: `[E2-AGENT]: E2 SETUP-REQUEST tx`) | The gNB's E2 Agent initiated the E2AP association and advertised its supported Service Models. |
| RIC receives E2 Setup Request | `ric.log` (line `27`: `[E2AP]: E2 SETUP-REQUEST rx from PLMN   1. 1 Node ID 3584 RAN type ngran_gNB`) | The Near-RT RIC received and decoded the gNB's identity (`PLMN 1.1`, `Node ID 3584`, `ngran_gNB`). |
| RIC accepts advertised RAN Function(s) | `ric.log` (lines `28–35`: `Accepting RAN function ID 2 [ORAN-E2SM-KPM]`, `3`, `142–148`) | The RIC validated the advertised Service Models and registered them as available for xApp subscriptions. |
| gNB receives E2 Setup Response | `gnb.log` (line `111`: `[E2-AGENT]: E2 SETUP RESPONSE rx`) | The gNB confirmed that the RIC accepted its registration, completing the E2 Setup handshake. |

* **Brief Answers:**
  1. **Node ID match:** Yes, `Node ID 3584` in `ric.log` (line 27) matches the decimal value `3584` computed from `gNB_ID = 0xe00` in Step 1. This match proves end-to-end identity consistency across the E2 interface—confirming that the Near-RT RIC registered the exact OAI gNB configured for this experiment.
  2. **Why `tx` alone is insufficient:** A `tx` log entry (`gnb.log` line 110) only proves that the gNB placed an `E2 SETUP-REQUEST` message onto its local SCTP socket; it does not prove that the RIC was running, reachable, able to decode the message, or willing to accept the gNB's RAN Functions. Only the pairing of `ric.log` acceptance (lines 27–35) and `gnb.log` `E2 SETUP RESPONSE rx` (line 111) proves a completed handshake.

---

## 3. Task 2: E42 Setup and E2 Node Discovery (15 points)

Command executed on Terminal D:
```bash
cd ~/openairinterface5g-v2.4.0/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"
./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

<img width="2740" height="1686" alt="Screenshot 2026-12-09 091316" src="https://github.com/user-attachments/assets/b5a847ac-5d78-4897-9ad6-b4bbbb50c4b3" />

*(Four required items visible in the screenshot and `xapp-hw.log`: lines `22–23` show `[xApp]: E42 SETUP-REQUEST tx` and `[xApp]: E42 SETUP-RESPONSE rx`; line `25` shows `Connected E2 nodes = 1`; line `26` shows `E2 node 0 info: nb_id 3584, mcc 1, mnc 1, mnc_digit_len 2, ran_type ngran_gNB`; line `27` shows `E2 node 0 supported RAN function's IDs:, 2, 3, 142, 143, 144, 145, 146, 148`.)*

**Recorded Fields (`xapp-hw.log`):**
```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

* **Brief Answers:**
  1. **Identity trace across three places:** Yes, `nb_id 3584` reported by `xapp_hw` (`xapp-hw.log` line 26) matches the RIC's `Node ID 3584` (`ric.log` line 27). This single configured value appears in three places: (1) the gNB configuration file (`gnb.sa.band78.106prb.rfsim.conf` line 9 as `gNB_ID = 0xe00`), (2) the Near-RT RIC log (`ric.log` line 27 as `Node ID 3584`), and (3) the xApp discovery output (`xapp-hw.log` line 26 as `nb_id 3584`).
  2. **Why the xApp connects to the RIC instead of the gNB:** In the O-RAN architecture, the Near-RT RIC acts as the central control-plane mediator and subscription multiplexer so multiple xApps can query or control RAN nodes without opening separate direct connections to every gNB. The gNB connects to the Near-RT RIC via the standard O-RAN **E2 interface** (`127.0.0.1:36421`), whereas the xApp connects to the Near-RT RIC via FlexRIC's local **E42 interface** (`127.0.0.1:36422`).

---

## 4. Data Collection Summary (Section 8)

Recorded IP addresses during the single 100-second measurement session:
```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```

---

## 5. Task 3: KPM Subscription and Indication (20 points)

### Step 1: Subscription evidence (10 points)

Command executed:
```bash
cd ~/openairinterface5g-v2.4.0
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
```

**Recorded Fields (`xapp-kpm.log`, lines 26–27):**
```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
```

<img width="1744" height="162" alt="Screenshot 2026-12-09 094432" src="https://github.com/user-attachments/assets/9b5d4761-fdcb-427f-a8be-3030ab19c629" />

* **Explanation (What Subscription adds beyond E2 Setup):**
  E2 Setup is purely a static capability advertisement proving that the gNB supports `ORAN-E2SM-KPM` (`RAN_FUNC_ID 2`)—no radio metrics are collected during E2 Setup. Sending `E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 1` (`xapp-kpm.log` line 26) and receiving `SUBSCRIPTION RESPONSE rx` (line 27) actively configures a periodic reporting trigger (`1000 ms`) and instructs the gNB to stream UE-level 3GPP KPM measurements back to this xApp.

---

### Step 2: KPM Indication evidence (10 points)

<img width="2356" height="816" alt="Screenshot 2026-12-09 092709" src="https://github.com/user-attachments/assets/1adc93a2-a635-4e0c-8add-07bf3fd097fb" />

*(UE-level report captured in screenshot and `xapp-kpm.log` — Report #100: `100 KPM ind_msg latency = 1796777790377973 [μs]`, `UE ID type = gNB, amf_ue_ngap_id = 4`, `ran_ue_id = 1`, `DRB.PdcpSduVolumeDL = 0 [Mb]`, `DRB.PdcpSduVolumeUL = 0 [Mb]`, `DRB.RlcSduDelayDl = 0.00 [μs]`, `DRB.UEThpDl = 0.00 [kbps]`, `DRB.UEThpUl = 0.00 [kbps]`, `RRU.PrbTotDl = 0 [%]`, `RRU.PrbTotUl = 0 [%]`.)*

* **Brief Answers:**
  1. **What KPM Indication proves beyond Subscription Response:** A `SUBSCRIPTION RESPONSE` only confirms that the subscription request was accepted by the gNB. The arrival of a `KPM ind_msg` (`RIC_INDICATION`) proves that the periodic reporting timer is actively firing at the gNB, the E2 Agent is reading live PDCP/MAC counters for the connected UE (`amf_ue_ngap_id = 4`, `ran_ue_id = 1`), and telemetry data is successfully flowing end-to-end to the xApp.
  2. **Two selected KPI values from the screenshot and what each measures (3GPP TS 28.552):**
     * **`DRB.UEThpDl = 0.00 [kbps]`:** Measures the effective downlink user-plane throughput delivered across the UE's Data Radio Bearers (DRBs) at the gNB PDCP layer during that 1-second reporting interval (`0.00 kbps` here because Report #100 occurred during the post-traffic Idle window at `t = 100 s`).
     * **`DRB.UEThpUl = 0.00 [kbps]`:** Measures the effective uplink user-plane throughput received from the UE across its DRBs at the gNB PDCP layer during that reporting interval (`0.00 kbps` in Idle).

---

## 6. Task 4: Idle, DL and UL Comparison (25 points)

### Step 1: The three-condition table (10 points)

All three rows are taken from the single 100-second `xapp_kpm_moni` run (`lab7-artifacts/xapp-kpm.log`, 100 total reports at 1-second intervals):

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Idle** *(0–15 s)* | `0.00 [kbps]` | `0.00 [kbps]` | `0 [%]` | `0 [%]` | Sample **#3** *(printed ID `3`, lines `52–60`)* |
| **DL (`-R`)** *(~15–45 s)* | **`41494.30 [kbps]`** | `363.41 [kbps]` | **`40 [%]`** | `6 [%]` | Sample **#31** *(printed ID `1`, lines `360–368`)* |
| **UL (no `-R`)** *(~55–85 s)* | `146.41 [kbps]` | **`11559.80 [kbps]`** | `0 [%]` | **`33 [%]`** | Sample **#71** *(printed ID `1`, lines `800–808`)* |

---

### Step 2: Downlink evidence (6 points)

<img width="2880" height="1672" alt="Screenshot 2026-12-09 092723" src="https://github.com/user-attachments/assets/7598638f-89a6-4665-9b7d-ab4c32e0b016" />
<img width="1514" height="1696" alt="Screenshot 2026-12-09 093705" src="https://github.com/user-attachments/assets/a310548c-6b4e-4d51-9a67-09dc8c17cc0d" />
<img width="1716" height="1708" alt="Screenshot 2026-12-09 093713" src="https://github.com/user-attachments/assets/4791d4a9-0c61-4840-9275-fc6d1d1e93b1" />

* **Explanation:** In reverse mode (`iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 30`), `oai-ext-dn` transmits to `oaitun_ue1` at **`41.5 Mbits/sec`** (`148 MBytes` received; sender `42.2 Mbits/sec`). In the matching KPM report (Sample #21), downlink throughput surges to **`DRB.UEThpDl = 41494.30 kbps` (`~41.49 Mbps`)** with **`RRU.PrbTotDl = 40%`** of downlink PRBs allocated, while `DRB.UEThpUl` remains low (`363.41 kbps`, `6%` PRBs) for TCP ACKs—confirming downlink-dominant traffic.

---

### Step 3: Uplink evidence (6 points)

<img width="2880" height="1692" alt="Screenshot 2026-12-09 092732" src="https://github.com/user-attachments/assets/6a88abe0-ae99-4943-aa1a-ceb751523a8b" />

*(Uplink KPM telemetry for Sample #71 is shown in `Screenshot 2026-12-09 093713.png` above alongside the `iperf3` Uplink summary here.)*

* **Explanation:** In normal mode (`iperf3 -B 10.0.0.2 -c 192.168.70.135 -t 30`), `oaitun_ue1` transmits to `oai-ext-dn` at **`11.6 Mbits/sec`** (`41.6 MBytes` sent; receiver `10.9 Mbits/sec`). In the matching KPM report (Sample #71), uplink throughput rises to **`DRB.UEThpUl = 11559.80 kbps` (`~11.56 Mbps`)** with **`RRU.PrbTotUl = 33%`** of uplink PRBs scheduled, while `DRB.UEThpDl` drops to `146.41 kbps` (`0%` DL PRBs) for returning TCP ACKs—confirming uplink-dominant traffic.

---

### Step 4: Comparison (3 points)

* **Direction-specific KPI shifts:** Moving from **Idle** (`0.00 kbps`, `0%` PRBs) to **DL** causes `DRB.UEThpDl` (`41,494.30 kbps`) and `RRU.PrbTotDl` (`40%`) to jump dramatically. Moving to **UL** shifts the load to `DRB.UEThpUl` (`11,559.80 kbps`) and `RRU.PrbTotUl` (`33%`).
* **Expected physical/protocol behaviors:** Neither opposite-direction KPI is zero during active transfers because TCP acknowledgements, HARQ feedback, and RRC/RLC control signaling require bidirectional transport. Furthermore, maximum UL throughput (`~11.6 Mbps`) is roughly one-third of DL throughput (`~41.5 Mbps`) because the Band 78 TDD frame structure allocates substantially more slots/symbols to downlink than uplink.

---

## 7. Task 5: Assemble the Procedure and Find Its Boundary (15 points)

### Step 1 & Step 3: Full Three-Lifeline MSC (including the absent `RIC Control Request`) (10 points)

```mermaid
sequenceDiagram
    autonumber
    participant xApp as KPM xApp
    participant RIC as Near-RT RIC
    participant gNB as gNB (E2 Agent)

    gNB->>RIC: 1. E2 Setup Request (PLMN 1.1, Node ID 3584, RAN Funcs)<br/>[gnb.log:110 | ric.log:27]
    RIC-->>gNB: 2. E2 Setup Response (Accept RAN Func IDs 2, 3, 142..148)<br/>[ric.log:28-35 | gnb.log:111]
    xApp->>RIC: 3. E42 Setup Request<br/>[xapp-kpm.log:22]
    RIC-->>xApp: 4. E42 Setup Response (Connected E2 nodes = 1)<br/>[xapp-kpm.log:23-25]
    xApp->>RIC: 5. RIC Subscription Request (RAN_FUNC_ID = 2)<br/>[xapp-kpm.log:26]
    RIC->>gNB: 5b. Relayed RIC Subscription Request (RAN_FUNC_ID = 2)<br/>[ric.log:49 | gnb.log:22734]
    RIC-->>xApp: 6. RIC Subscription Response<br/>[xapp-kpm.log:27]
    loop Periodic every 1000 ms (100 reports: Idle / DL / UL)
        gNB-->>xApp: 7. RIC Indication carrying KPM report (UEThpDl/Ul, PrbTotDl/Ul)<br/>[xapp-kpm.log:30-1127]
    end
    xApp--xRIC: [ABSENT] RIC Control Request (E2SM-RC) — Never sent in this lab
    RIC--xgNB: [ABSENT] RIC Control Request — Scheduler remains unmodified
```

---

### Step 2: Separate capability, data and control (5 points)

| Claim | True in this lab? | Your evidence |
| :--- | :---: | :--- |
| **The gNB supports the KPM Service Model** | **True** | `ric.log` line `28`: `[NEAR-RIC]: Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` (advertised by gNB in `gnb.log` line `110`). |
| **The RIC knows this gNB exists** | **True** | `ric.log` line `27`: `[E2AP]: E2 SETUP-REQUEST rx from PLMN   1. 1 Node ID 3584 RAN type ngran_gNB` (and `xapp-hw.log` line `25`: `Connected E2 nodes = 1`). |
| **An xApp receives KPM measurements from this gNB** | **True** | `xapp-kpm.log` lines `360–368`: `1 KPM ind_msg latency = 1796777721392887 [μs]` with `UE ID type = gNB, amf_ue_ngap_id = 4` and `DRB.UEThpDl = 41494.30 [kbps]`. |
| **An xApp changed the gNB scheduler** | **False** | Zero occurrences of `RIC_CONTROL_REQUEST` or `CONTROL` actions across `xapp-kpm.log`, `ric.log`, and `gnb.log`; `xapp_kpm_moni` subscribes solely to `RAN_FUNC_ID 2` (`ORAN-E2SM-KPM`, `xapp-kpm.log` line `26`) and cleanly deletes its subscription at lines `1129–1130`. |

---

### Step 3: Control Boundary Explanation (3 points)

* **Log line proving KPM data reached the xApp:** `xapp-kpm.log` line `30` (`1 KPM ind_msg latency = 1796777691384539 [μs]`) and lines `360–368` (`DRB.UEThpDl = 41494.30 [kbps]`) prove that periodic KPM measurements were delivered from the gNB to the xApp.
* **Absent event proving no RAN control took place:** The complete absence of any **`RIC_CONTROL_REQUEST`** (E2AP Control procedure / `ORAN-E2SM-RC` payload) in `xapp-kpm.log`, `ric.log`, and `gnb.log` proves that no RAN control occurred.
* **Why absence is legitimate evidence:** In O-RAN's E2AP specification, a Near-RT RIC or xApp can only modify gNB radio resource allocation or scheduling policies by explicitly transmitting a `RIC_CONTROL_REQUEST` message over E2. Because every E2AP/E42AP message sent or received by the xApp, RIC, and gNB E2 Agent is logged in these files, verifying that `RIC_CONTROL_REQUEST` never appears—even though `ORAN-E2SM-RC` (`ID 3`) was advertised during E2 Setup—proves conclusively that the gNB MAC scheduler ran untouched in open-loop monitoring mode.
