# Wireless Communications Study Notes Template
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Personal Information
- Name: Bui Huu Phuoc (裴有福)
- number: B11202010
- Research Direction: SI/PI Packaging (not yet selected)
- Briefly summarize your background and why you want to take this course: I am an Bachelor student with a strong interest in telecommunications. I take this course to gain hands-on experience with 5G Standalone networks, Open RAN (O-RAN) architectures, and protocol analysis using Wireshark. This will help me bridge the gap between theoretical knowledge and practical network deployment!

## :notebook_with_decorative_cover: Assignment

- **LAB 0: Basic wireshark operation and capture**
    - Delivery: [My Lab 0 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab0/report.md)

- **LAB1: Analyzing UE–gNB Connectivity in an OAI 5G SA Network **
    - Assignment Information: [Lab1](https://hackmd.io/A4w9WqU8R4mYgvaWxj6J1A?view)
    - **Deadline : 12:00, Sep. 28**
    - Goal:
In this lab, you will use Wireshark to analyze how a UE establishes an RRC connection with an OAI gNB and then registers with the 5G Core.
    - Delivery: [My Lab 1 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab1/report.md)
    - [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeY8uVnBUwJ6l6CwQ6arx3JHthTJupHBeA2WwyD-EUIYqHHrg/viewform?usp=header) (DL: 23:59, Sep. 30)

- **LAB2 : gNB TDD Traffic Analysis
    -  Assignment Information: [Lab2](https://hackmd.io/@Z4OmT2gcTXeLxBPXrn-2SQ/BJkbO0juze)
    -  **Deadline : 12:00, Oct. 5**
    - Goal:
In this lab,you will compare three 5-second UDP iperf3 tests. You will learn how TDD slot allocation can affect downlink and uplink performance.
    - - delivery: [My Lab 2 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/tree/main/Lab2).
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScz-Kt_9ArkXOl8sG99549xqGK7W7vAqoY4lbbc3ph03zvFaw/viewform?usp=dialog) (DL: 23:59, Oct.7)
- **LAB 3 : Deploying a 5G Standalone Network Using OpenAirInterface**
    -  Assignment Information: [Lab3](https://hackmd.io/@RayCheng/B1EfJ1uPfl)
    -  **Date: Nov 11, 2026**
    - Goal:
In this lab, you will deploy your own 5G Standalone (SA) network using OpenAirInterface (OAI), verify the complete connection, investigate RFsimulator communication, perform active network measurements, and troubleshoot a controlled connection failure.
    - Delivery: [My Lab 3 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab3/report.md)
    -  [ ] Peer review : [Vote the Top3](https://forms.gle/GzdMZ3pXNp3FAmWGA)

- **LAB 4 : 5G CU/DU Split Deployment and F1-C/F1-U Analysis**
    -  **Date: Nov 18, 2026**
    - Goal:
In this lab, you will replace the monolithic gNB from Lab 3 with a split gNB-CU and gNB-DU. Capture and analyze both F1-C (F1AP over SCTP) and F1-U (GTP-U over UDP) in a single PCAP file. Verify that the UE can still establish a PDU session and reach the external data network.
    - Delivery: [My Lab 4 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab4/report.md)
    -  [ ] Peer review : [Vote the Top3](https://forms.gle/dZknk7FfgeMVy5gW8)
- **LAB 5 : From Initial Access to RRC Connection Setup**
  - **Date: Nov 25, 2026**
  - Goal:
    In this lab, you will trace a successful 5G NR Initial Access procedure from cell search to `RRC_CONNECTED` using UE logs and Wireshark MAC-NR PCAP to identify MIB/SIB1, 4-step Random Access (Msg1–Msg4), and RRC setup messages, then reconstruct the UE–gNB message sequence and distinguish RAN access from 5GC registration.
  - Delivery: [My Lab 5 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab5/report.md)
  -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSfpKvx7YearQIE6tBgbepTxCc5qGPC8sktOcpu58qNb8HB_iA/viewform)
- **LAB 6: NTN Initial Access and RRC Connection Setup**
  - Assignment Information: [Lab6](https://github.com/zongyi0311/WC-course-2026/tree/main/Lab6)
  - **Date: Dec 2, 2026**
  - Goal:
    In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information (`MIB`, `SIB1`, `SIB19`), completes Random Access, and establishes an RRC connection (`RRCSetupComplete` and `RRC_CONNECTED`) in an NTN environment with long propagation delay and Doppler shift, then compare the NTN procedure against terrestrial NR.
  - Delivery: [My Lab 6 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab6/report.md)
  -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/u/0/d/e/1FAIpQLSf7LuYRp0jTmfN4hQoChR6NOzXS5q7o7MQa-VEUOvX5YjM2xg/formResponse)
- **LAB 7: O-RAN Near-RT RIC and xApp**
  - Assignment Information: [Lab7](https://github.com/zongyi0311/WC-course-2026/blob/main/Lab7/Lab7.md)
  - **Date: Dec 9, 2026**
  - Goal:
    In this lab, you will deploy FlexRIC as an O-RAN Near-RT RIC connected to an OAI 5G SA gNB over the E2 interface, verify E2 Setup and E42 node discovery (`xapp_hw`), subscribe to periodic UE-level 3GPP KPM measurements (`xapp_kpm_moni`), compare KPI behavior across Idle, Downlink, and Uplink `iperf3` traffic phases, and reconstruct the end-to-end E2/E42 message sequence chart while identifying the open-loop control boundary.
  - Delivery: [My Lab 7 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab7/report.md)
  -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScpTLLROBw1Hvy7dODd7aZQt83lIx5AdUedCdexvX-4gMDTjw/viewform)
- **LAB 8: Channel Models and KPM Observation**
  - **Date: Dec 16, 2026**
  - Goal:
    In this lab, you will enable OAI RFsimulator channel models (`chanmod`) and the telnet server (`telnetsrv`) on the gNB–Near-RT RIC–KPM xApp pipeline, dynamically adjust `noise_power_dB` via telnet between good (`-60 dB`) and degraded (`-5 dB`) downlink conditions, compare KPM telemetry (`DRB.UEThpDl`, `RRU.PrbTotDl`, `DRB.RlcSduDelayDl`) and PHY/MAC HARQ statistics, and explain why PRB utilization alone cannot determine channel quality or throughput.
  - Delivery: [My Lab 8 Report](https://github.com/Paul-6526/WC-2026-B11202010-Bui-Huu-Phuoc/blob/main/Lab8/README.md)
  -  [ ] Peer review : [Vote the Top3]
