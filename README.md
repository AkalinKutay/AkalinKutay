# Hi, I'm Kutay 👋

**RF / Electronic Warfare Engineer — Cellular Signal Intelligence & SDR Security Research**

I build passive cellular decoders and controlled attack environments across **GSM, WCDMA, and LTE** — focusing on the parts of the stack most open-source tools leave out. Day job: RF/EW, SIGINT, and tactical communications in the defense industry. Off-hours: turning raw IQ into decoded signaling.

📍 Ankara, Turkey · 🔗 [LinkedIn](https://www.linkedin.com/in/akalinkutay/) · ✉️ akalinkutay@gmail.com

---

### 🔬 Focus

- **Passive cellular decoding** — PHY → RRC/L3, from raw IQ samples to decoded System Information
- **SDR signal processing** — GNU Radio, SoapySDR, cell search, channel coding, ASN.1
- **Cellular security research** — rogue base station / IMSI-catcher analysis and detection
- **EW / SIGINT** — spectrum monitoring, direction finding, GNSS denial

---

### 📌 Featured Projects

**[wcdma-decoder](https://github.com/AkalinKutay/wcdma-decoder)** · `Python`
A complete passive **3G / WCDMA** receiver — from raw IQ to decoded RRC system information. P-SCH/S-SCH cell search, CPICH channel estimation, vectorized R=1/2 K=9 Viterbi decoding, and ASN.1 UPER parsing (MIB, SIB3/5/11/11bis/19) per 3GPP TS 25.331. Fills the WCDMA gap left by srsRAN and Osmocom.

**[gsm-neighbor-scanner](https://github.com/AkalinKutay/gsm-neighbor-scanner)** · `Python`
A **2G / GSM** BCCH scanner that decodes System Information (SI2/SI3/SI4), maps neighbor-cell allocations and full network topology, and outputs CSV/JSON/PCAP. Dynamic early-termination cuts scan time from ~25s to 3–4s.

**[lte-hold-uplink](https://github.com/AkalinKutay/lte-hold-uplink)** · `C`
A controlled-lab **4G / LTE** handover-redirect rogue eNodeB on OpenAirInterface — a reference attack environment for SIGINT and rogue-BTS detection research. Stages legitimate vs. rogue eNodeB against an EPC core with full capture/analysis tooling.

> Together: passive signal intelligence across **2G → 3G → 4G**, plus attack simulation for defensive research.

---

### 🛠️ Tech

`Python` · `C / C++` · `GNU Radio` · `Embedded Linux` · `SoapySDR`
`USRP (B/N/X)` · `LimeSDR` · `HackRF` · `RTL-SDR`
`srsRAN` · `OpenAirInterface` · `Open5GS` · `Osmocom` · `Wireshark` · `TEMS`

**Protocols:** 5G NR · LTE · WCDMA/UMTS · GSM · NAS · RRC · ASN.1 (UPER)
