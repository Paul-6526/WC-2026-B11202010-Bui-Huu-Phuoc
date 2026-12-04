# Lab 6: NTN Initial Access and RRC Connection Setup

## 1. Lab Goal
The objective of this lab is to use the OAI RFsimulator (`ntn-leo` configuration, Band 254) to simulate a transparent LEO satellite channel and trace how an NR UE performs initial synchronization, reads system information (`MIB`, `SIB1`, `SIB19`), completes 4-step Random Access (`Msg1`–`Msg4`), and establishes an RRC connection (`RRCSetupComplete` and `NR_RRC_CONNECTED`) under long propagation delay and Doppler shift. Finally, this report compares the NTN LEO procedure against the terrestrial NR procedure from Lab 5.

---

## 2. Task 1: LEO Channel and Initial Synchronization

### Step 1: Find the LEO Channel and Synchronization Evidence

**Extracted Values (`Lab6-NTN-ue.log`):**
- **Satellite orbit height:** `600` km *(verify exact line in your `grep` screenshot)*
- **Configured propagation delay:** `20` ms (`--rfsimulator.prop_delay 20`)
- **Observed downlink delay:** `16.580293` ms *(also observed `18.147182` ms / `18.885125` ms as satellite moves)*
- **Observed DL Doppler shift:** `57.245146` kHz *(also observed `57.332480` kHz / `57.341459` kHz)*
- **PCI:** `0`

<img width="2880" height="1336" alt="Screenshot 2026-12-02 085547" src="https://github.com/user-attachments/assets/f47470b9-d3fc-44df-be6e-4d19cb70de7d" />

<img width="2880" height="1316" alt="Screenshot 2026-12-02 100404" src="https://github.com/user-attachments/assets/fd6c3157-d089-4641-93de-59226c4e6a0d" />

**Questions & Answers:**
1. **What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?**
   `propagation delay` (`20 ms`) is the baseline propagation delay configured for the RFsimulator channel, whereas `Downlink delay` (`16.580293 ms`) is the instantaneous one-way downlink delay computed dynamically from the LEO satellite orbital geometry at that simulation timestamp. They differ because the LEO satellite continuously moves along its orbit—changing the slant range between the satellite and the UE—and because of simulation sample/slot quantization.
2. **Which line proves that the UE successfully found and synchronized with the cell?**
   The line `Initial sync successful, PCI: 0` (along with `Initial sync: pbch decoded sucessfully, ssb index 0` and `UE synchronized!`) proves that the UE detected cell `PCI = 0` and completed time/frequency synchronization.

---

## 3. Task 2: NR and NTN System Information

### Step 1: Find MIB and SIB1

**Extracted Values (`Lab6-NTN-macnr.pcap`):**
- **MIB frame number:** `3` *(verify against your MIB screenshot)*
- **MIB transport channel:** `BCH (0)`
- **SIB1 frame number:** `4`
- **SIB1 transport channel:** `DL-SCH (4)`
- **SIB1 trackingAreaCode:** `40960` (`0x00a000`)

**MIB Evidence:**
<img width="2298" height="1374" alt="Screenshot 2026-12-02 091359" src="https://github.com/user-attachments/assets/cd1b19ed-2c73-4248-9bf3-bc5122ecaa9b" />


**SIB1 Evidence:**

<img width="2880" height="1638" alt="Screenshot 2026-12-02 092027" src="https://github.com/user-attachments/assets/c3bfe010-f7cc-4722-bdc8-e5eb4d8af3c0" />

**Questions & Answers:**
1. **Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?**
   The gNB broadcasts `MIB` and `SIB1` periodically so that any UE powering on, entering cell coverage, or re-acquiring synchronization can decode essential cell parameters at any time without needing a dedicated unicast message.
2. **Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?**
   `MIB` provides the physical/control parameters (such as common subcarrier spacing and CORESET #0 / SearchSpace #0) required to locate and decode `SIB1`, while `SIB1` provides cell access parameters (`PLMN`, `TAC = 40960`, SI scheduling, and RACH configuration) required before the UE can read `SIB19` and initiate Random Access.

---

### Step 2: Find SIB19

**Extracted Values (`Lab6-NTN-macnr.pcap` & `Lab6-NTN-ue.log`):**
- **SIB19 frame number:** `36`
- **Transport channel:** `DL-SCH (4)`
- **ntn-UlSyncValidityDuration-r17:** `s5 (0)`
- **cellSpecificKoffset-r17:** `40`
- **ta-Common-r17:** `4627000`
- **ta-CommonDrift-r17:** `-230000`
- **ephemerisInfo-r17 type:** `positionVelocity-r17 (0)`
- **UE Log Confirmation:** `Found SIB19` (line `109`), `k_offset = 40 ms (40 slots)`, `total_ta_ms = 37.655490 ms`, `computed timing_advance = 289163 samples` (line `112`)

**Wireshark SIB19 Evidence:**
<img width="2880" height="1546" alt="Screenshot 2026-12-02 092324" src="https://github.com/user-attachments/assets/e568f1bc-3dc8-421a-b6e4-2b101810b45b" />

**UE Log SIB19 Evidence:**
<img width="2880" height="1340" alt="Screenshot 2026-12-02 095413" src="https://github.com/user-attachments/assets/7b7f9bbd-fea5-4e37-8dab-ea97bbc24184" />

**Questions & Answers:**
1. **Compared with MIB and SIB1, what additional type of information does SIB19 provide?**
   `SIB19` (3GPP Release 17) provides NTN-specific assistance parameters that are absent from `MIB` and `SIB1`, including uplink synchronization validity duration (`ntn-UlSyncValidityDuration-r17`), scheduling offset (`cellSpecificKoffset-r17`), common timing advance and drift (`ta-Common-r17`, `ta-CommonDrift-r17`), and satellite position/velocity ephemeris (`ephemerisInfo-r17`).
2. **Why does an NTN UE need timing/drift and satellite position/velocity information?**
   Because a LEO satellite moves rapidly at high altitude, causing a large and continuously changing propagation delay and Doppler shift, the UE needs ephemeris and TA/drift parameters to pre-compensate uplink timing and frequency so its transmissions arrive within the gNB's reception window.
3. **Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?**
   Yes, `cellSpecificKoffset-r17 = 40` in Wireshark (`Frame 36`) matches `k_offset = 40 ms (40 slots)` in the UE log (line `112`). This proves that the UE successfully received and decoded `SIB19` and applied the NTN timing offset parameter to its PHY/MAC layer.

---

## 4. Task 3: Random Access

### Step 1: Find Msg1 PRACH

**Extracted Values:**
- **UE Log (`Lab6-NTN-ue.log`):**
  - **Number of PRACH transmissions in UE log:** `525` (`grep -nE 'placing PRACH' lab6-artifacts/Lab6-NTN-ue.log | wc -l`)
  - **Successful-chain PRACH `frame.slot`:** `294.4` *(verify against your successful chain in the UE log)*
  - **Successful-chain `preambleIndex`:** `62`
- **Wireshark (`Lab6-NTN-macnr.pcap`):**
  - **PRACH tracer frame number:** `8963` (`RACH Preamble chosen`)
  - **RAPID:** `62`
  - **RACH Attempt Number:** `0`

**UE Log Evidence:**
<img width="2880" height="1332" alt="Screenshot 2026-12-02 085928" src="https://github.com/user-attachments/assets/d2549638-ca51-408a-b411-01f3daf55fa5" />

**Wireshark Evidence:**
<img width="2298" height="658" alt="Screenshot 2026-12-02 092649" src="https://github.com/user-attachments/assets/b2e45595-5340-4aee-8376-526839a41c2f" />

**Questions & Answers:**
1. **Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?**
   `preambleIndex = 62` in the UE log matches `RAPID = 62` in the gNB tracer (`Frame 8963`). This indicates that the gNB successfully detected the exact PRACH preamble transmitted by the UE.
2. **If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?**
   No. Over a simulated LEO satellite channel with long propagation delay and ~57 kHz Doppler shift, the UE may transmit multiple PRACH preambles that are missed, corrupted, not decoded by the gNB, or fall outside the gNB's detection window.

---

### Step 2: Find Msg2 RAR

**Extracted Values (`Lab6-NTN-macnr.pcap`):**
- **RAR frame number:** `8965`
- **RA-RNTI:** `57` (`0x0039`)
- **RAPID:** `62`
- **Timing Advance:** `3`
- **Temporary C-RNTI:** `1739` (`0x06cb`)

<img width="2880" height="1544" alt="Screenshot 2026-12-02 092856" src="https://github.com/user-attachments/assets/25ab5b52-8879-413f-a72d-4094d2f17386" />

**Questions & Answers:**
1. **Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?**
   Yes, `RAPID = 62` in `Frame 8965` matches `preambleIndex = 62` from Step 1. This indicates that the gNB's Random Access Response (Msg2) is directed to the UE's preamble `62`.
2. **What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?**
   The `Temporary C-RNTI` (`1739` in `Frame 8965`) temporarily identifies the UE for Msg3 (`RRCSetupRequest`) and Msg4 (`RRCSetup` / Contention Resolution) before being promoted to the permanent `C-RNTI`. The same RNTI for a given RA chain appears again in `RRCSetupRequest`, `RRCSetup`, and `RRCSetupComplete`.

---

## 5. Task 4: RRC Connection Setup

### Step 1: Find Msg3 `RRCSetupRequest`

**Extracted Values (`Lab6-NTN-macnr.pcap`):**
- **RRCSetupRequest frame number:** `14921`
- **Context RNTI:** `64588` (`0xfc4c`)
- **ue-Identity type:** `randomValue (1)`
- **establishmentCause:** `mo-Signalling (3)`

<img width="2880" height="1496" alt="Screenshot 2026-12-02 093510" src="https://github.com/user-attachments/assets/cc25aa64-d816-450f-b898-0209e5dae122" />

**Questions & Answers:**
1. **Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?**
   `Frame 14921` (`Context RNTI = 64588`) belongs to a later RA attempt (~124.47 s) than `Frame 8965` (`Temporary C-RNTI = 1739`, ~86.35 s). Within the same successful RA chain, the Msg3 `Context RNTI` must match the RAR's `Temporary C-RNTI` to confirm that the UE used the uplink grant and temporary identity assigned in Msg2.
2. **Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?**
   No. `RRCSetupRequest` is only the UE's initial uplink request on `UL-CCCH`; contention resolution has not yet completed, the gNB has not yet configured `SRB1` via `RRCSetup`, and the UE has not yet confirmed with `RRCSetupComplete`.

---

### Step 2: Find Msg4 `RRCSetup`

**Extracted Values (`Lab6-NTN-macnr.pcap`):**
- **RRCSetup frame number:** `14922`
- **Context RNTI:** `64588` (`0xfc4c`)
- **rrc-TransactionIdentifier:** `1`
- **Contention Resolution present:** `Yes`
- **SRB identity:** `1`

<img width="2880" height="1620" alt="Screenshot 2026-12-02 094007" src="https://github.com/user-attachments/assets/c97940c6-1510-4f5a-bfd0-deb94c29e16a" />

**Questions & Answers:**
1. **Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?**
   `RRCSetup` (Msg4) is sent **from the gNB to the UE** on `DL-CCCH`. It resolves contention and delivers the RRC connection configuration to the UE.
2. **`Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?**
   The gNB completes random-access contention resolution (confirming this UE won contention and promoting its `Temporary C-RNTI` to `C-RNTI`) while simultaneously configuring Signaling Radio Bearer `SRB1` and the `masterCellGroup` radio parameters.

---

### Step 3: Find `RRCSetupComplete`

**Extracted Values (`Lab6-NTN-macnr.pcap` & Logs):**
- **RRCSetupComplete frame number:** Not decoded in gNB PCAP *(in the latest run `RNTI = 62279` / `0xf347`, Wireshark shows `RRC Setup Request` in `Frame 836` and 4 `RRC Setup` retransmissions in `Frames 837, 846, 853, 858` because the uplink PDU was lost over the simulated LEO link; UE log confirms `Generating RRCSetupComplete` at lines `1973` / `2552` and `208`)*
- **Context RNTI:** `62279` (`0xf347`) in latest run (`64588` / `0xfc4c` in `Frames 14921–14922`)
- **rrc-TransactionIdentifier:** `1` *(matches `RRCSetup` transaction ID)*
- **selectedPLMN-Identity:** `1` *(expected in `RRCSetupComplete` for PLMN `208.95`)*

<img width="2880" height="1586" alt="Screenshot 2026-12-02 102142" src="https://github.com/user-attachments/assets/d26ee53d-cba5-4a24-be5a-d32df8070d1a" />
<img width="2880" height="1294" alt="Screenshot 2026-12-02 101631" src="https://github.com/user-attachments/assets/d7483300-51dc-4a7e-a7a1-026856323894" />

**Questions & Answers:**
1. **Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?**
   In a complete capture of a single successful exchange, matching RNTI and `rrc-TransactionIdentifier = 1` prove that `RRCSetupComplete` is the direct uplink response to the gNB's `RRCSetup` for that UE context. In our NTN LEO RFsimulator capture (`RNTI = 62279`), the UE generated `RRCSetupComplete`, but the gNB T-tracer did not receive/decode the uplink PDU due to satellite link delay/Doppler drift, causing the gNB to retransmit `RRCSetup`.
2. **Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?**
   `RRCSetupComplete` completes the **RRC Connection Setup** procedure. Even though it can encapsulate a `dedicatedNAS-Message` (such as a NAS Registration Request), it does **not** mean 5GC Registration is complete, because registration requires further NAS exchanges with the AMF.

---

### Step 4: Confirm the RRC State

**Extracted Values (`Lab6-NTN-ue.log`):**
- `4-Step RA procedure succeeded`: line `1968` *(also line `2546`)*
- `Received NR_RRCSetup`: line `1969` *(also line `2547`)*
- `State = NR_RRC_CONNECTED`: line `1971` *(also line `2549`)*
- `Generating RRCSetupComplete`: line `1973` *(also line `2552`)*

<img width="2880" height="1340" alt="Screenshot 2026-12-02 095413" src="https://github.com/user-attachments/assets/29381bc7-ffc8-444a-adb7-1c7d79213894" />

**Questions & Answers:**
1. **Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?**
   `4-Step RA procedure succeeded` only confirms that MAC-layer Random Access and Contention Resolution succeeded; it does not prove that the RRC layer processed `RRCSetup`, transitioned to `NR_RRC_CONNECTED`, and generated `RRCSetupComplete`.
2. **What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?**
   `State = NR_RRC_CONNECTED` proves that the UE's RRC state machine has transitioned from `RRC_IDLE` to `RRC_CONNECTED` with `SRB1` configured. It does **not** prove that 5GC Registration or PDU Session establishment are complete, as those are higher-layer NAS/Core procedures.

---

## 6. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR

### Step 1: NTN Initial Access MSC

```mermaid
sequenceDiagram
    autonumber
    participant UE
    participant gNB

    Note over UE,gNB: 1. LEO channel, propagation delay, and Doppler shift<br/>[UE log: prop_delay=20 ms, Downlink delay=16.58 ms, Doppler=57.25 kHz]
    Note over UE: 2. Cell Search / Initial Synchronization<br/>[UE log: Initial sync successful, PCI=0]
    gNB-->>UE: 3. MIB, SIB1, and SIB19 broadcast<br/>[Wireshark: MIB Frame 3, SIB1 Frame 4, SIB19 Frame 36; UE log line 109]
    UE->>gNB: 4. Msg1 PRACH<br/>[Wireshark: Frame 8963 RAPID=62; UE log: preambleIndex=62]
    gNB-->>UE: 5. Msg2 RAR (RA-RNTI=57, RAPID=62, TA=3, TC-RNTI=1739)<br/>[Wireshark: Frame 8965]
    UE->>gNB: 6. Msg3 RRCSetupRequest<br/>[Wireshark: Frame 14921 RNTI=64588; Frame 836 RNTI=62279]
    gNB-->>UE: 7. Msg4 RRCSetup + Contention Resolution<br/>[Wireshark: Frame 14922 RNTI=64588, TxID=1; Frames 837–858 RNTI=62279]
    UE->>gNB: 8. RRCSetupComplete<br/>[UE log: lines 1973, 2552 Generating RRCSetupComplete; UL PDU missed in gNB PCAP]
    Note over UE: 9. State = NR_RRC_CONNECTED<br/>[UE log: lines 1971, 2549 State = NR_RRC_CONNECTED]
```

---

### Step 2: Compare Against the Terrestrial Procedure (Lab 5 Reference)

**Reference Terrestrial MSC (Lab 5 — Band 78 rfsim):**
```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

**Comparison Table:**

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| **Message sequence and message names** | Cell Search/Sync → MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete → `RRC_CONNECTED` | Same core 4-step RA and RRC setup sequence, with `SIB19` added for NTN parameters and repeated `RRCSetup` retransmissions in gNB capture when uplink `RRCSetupComplete` is lost | Different | Wireshark Frames `3`, `4`, `36`, `8963`, `8965`, `14921`–`14922`, `836`–`858`; UE log lines `1968`–`1973` |
| **System information the UE must read** | `MIB` and `SIB1` | `MIB`, `SIB1` (`TAC = 40960`), and **`SIB19`** (`cellSpecificKoffset-r17 = 40`, `ta-Common-r17`, `ta-CommonDrift-r17`, `ephemerisInfo-r17`) | Different | Wireshark Frame `3` (`MIB`), Frame `4` (`SIB1`), Frame `36` (`SIB19`); UE log line `109` (`Found SIB19`) |
| **Timing relationship between Msg2 and Msg3** | Low terrestrial propagation delay; standard NR slot timing without large orbital offset | Large LEO propagation delay (~16.58–18.89 ms one-way; `prop_delay = 20 ms`) with `k_offset = 40 ms (40 slots)` and TA/drift compensation | Different | UE log line `112` (`k_offset = 40 ms`, `total_ta_ms = 37.655490 ms`), `Downlink delay 16.580293 ms` |
| **Number of Msg1 transmissions** | Single PRACH transmission (`Frame 489`, `RAPID = 16`) | Multiple PRACH transmissions (`525` logged attempts) due to LEO delay, ~57 kHz Doppler shift, and missed RAR windows | Different | UE log `grep -nE 'placing PRACH' ... \| wc -l` (`525`) and `RAR reception failed`; Wireshark Frames `8963`, `8964`, `8978`, `8979` |
| **Source of the timing advance** | Assigned via `Msg2 RAR` (`TA = 0`) based on short terrestrial RTT | Combines NTN common TA/drift and ephemeris from `SIB19` with residual `Timing Advance` (`TA = 3`) in `Msg2 RAR` | Different | Wireshark Frame `36` (`SIB19` `ta-Common-r17 = 4627000`, `ta-CommonDrift-r17 = -230000`), Frame `8965` (`TA = 3`), UE log line `112` (`computed timing_advance = 289163 samples`) |
| **Final RRC state** | `RRC_CONNECTED` (`NR_RRC_CONNECTED`) | `NR_RRC_CONNECTED` | Same | UE log lines `1968` (`4-Step RA procedure succeeded`) and `1971` (`State = NR_RRC_CONNECTED`) |

---

### Step 3: Separate Protocol Differences From Parameter Differences

1. **Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.**
   - **Message sequence and message names (Parameters/radio channel behavior, not a new core procedure):** The underlying 4-step RACH and RRC setup state flow is unchanged, while `SIB19` and `RRCSetup` retransmissions reflect NTN configuration and LEO link loss.
   - **System information the UE must read (Parameter/configuration difference):** Reading `SIB19` adds NTN orbital and timing parameters on top of `MIB`/`SIB1` rather than changing the core random-access protocol.
   - **Timing relationship between Msg2 and Msg3 (Timing/parameter difference):** The shifted timing between Msg2 and Msg3 is caused by the ~16–20 ms LEO propagation delay and `40 ms` `k_offset` parameter rather than a different Msg2/Msg3 message format.
   - **Number of Msg1 transmissions (Radio channel difference):** Repeated PRACH transmissions are caused by LEO channel delay and ~57 kHz Doppler shift causing missed RAR windows, not a change in the PRACH protocol.
   - **Source of the timing advance (Parameter/radio channel difference):** Pre-compensating timing advance using `SIB19` ephemeris and common TA/drift alongside RAR TA adapts to the satellite distance and velocity without altering the MAC TA signaling mechanism.
   - **Final RRC state (Same protocol state):** Both labs terminate the RRC setup procedure in the exact same `RRC_CONNECTED` (`NR_RRC_CONNECTED`) protocol state.

2. **Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.**
   - **Meaning:** Yes, at the RRC state-machine level, `RRC_CONNECTED` (`NR_RRC_CONNECTED`) means the same thing in both labs: the UE has completed RRC connection setup with `SRB1` configured and is in the connected state.
   - **What it proves:** In **Lab 5**, it proves successful RAN initial access over a low-delay terrestrial link; in **Lab 6**, it proves the UE synchronized under LEO Doppler/delay, applied `SIB19` NTN timing compensation, and completed 4-step RA over the simulated satellite channel.
   - **What it does not prove:** In both labs, it does **not** prove that 5GC NAS Registration, PDU Session establishment, or user-plane traffic succeeded; specifically in **Lab 6**, reaching `NR_RRC_CONNECTED` on the UE side also does **not** prove a loss-free link, that the gNB/T-tracer decoded the uplink `RRCSetupComplete` PDU, or that the connection will remain stable as the LEO satellite continues moving.
