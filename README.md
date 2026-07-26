<h1 align="center">KUTAY FURKAN AKALIN</h1>
<p align="center"><b>RF · ELECTRONIC WARFARE · SIGNAL INTELLIGENCE</b></p>
<p align="center"><i>If it transmits, it can be found. If it's encoded, it can be broken down.</i></p>

```
> spectrum: 700 MHz — 6 GHz
> targets:  2G · 3G · 4G · 5G NR
> mode:     passive decode // controlled attack // detection
> status:   listening.
```

---

I turn raw IQ into decoded signaling. I build the parts of the cellular stack that open-source leaves blank — the silent, the legacy, the overlooked. By day: RF/EW and SIGINT for the defense industry. Off the clock: I take radio protocols apart down to the bit.

No hardware hides. No broadcast stays private.

---

### ▚ CAPABILITIES

- **Decode what others can't** — full receiver chains from PHY to L3: cell search, channel coding, ASN.1. Down to the raw bits.
- **Hunt rogue infrastructure** — IMSI-catcher and rogue-BTS analysis, anomaly detection, RF fingerprinting.
- **Own the spectrum** — SDR integration across USRP, LimeSDR, HackRF, RTL-SDR. Direction finding, spectrum monitoring, GNSS denial.
- **Ship it hardened** — embedded Linux, 24/7 unattended field operation, 48 systems delivered across land and air.

---

### ▚ ARSENAL

**[wcdma-decoder](https://github.com/AkalinKutay/wcdma-decoder)** — `Python` · **3G**
A complete passive WCDMA receiver. Raw IQ in, decoded RRC system information out. P-SCH/S-SCH cell search, CPICH channel estimation, vectorized R=1/2 K=9 Viterbi, ASN.1 UPER parsing (MIB, SIB3/5/11/11bis/19) per 3GPP TS 25.331. **The WCDMA piece srsRAN and Osmocom never built.**

**[gsm-neighbor-scanner](https://github.com/AkalinKutay/gsm-neighbor-scanner)** — `Python` · **2G**
Tunes any GSM BCCH, decodes System Information, maps the entire neighbor-cell topology to CSV/JSON/PCAP. Dynamic early-termination drops scan time from 25s to **3–4s**.

**[lte-hold-uplink](https://github.com/AkalinKutay/lte-hold-uplink)** — `C` · **4G**
A handover-redirect rogue eNodeB on OpenAirInterface. Pulls the UE onto attacker-controlled airspace — built as a reference attack environment for the detectors that hunt it.

> **2G → 3G → 4G.** Passive intelligence, end to end. Plus the attacks — so I can build what stops them.

---

### ▚ STACK

`Python` · `C / C++` · `GNU Radio` · `Embedded Linux` · `SoapySDR`
`USRP B/N/X` · `LimeSDR` · `HackRF` · `RTL-SDR`
`srsRAN` · `OpenAirInterface` · `Open5GS` · `Osmocom` · `Wireshark` · `TEMS`
**Protocols:** 5G NR · LTE · WCDMA/UMTS · GSM · NAS · RRC · ASN.1 (UPER)

---

<p align="center">
📍 Ankara, Turkey &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/akalinkutay/">LinkedIn</a> &nbsp;·&nbsp; akalinkutay@gmail.com
</p>
<p align="center"><i>The spectrum talks. I listen.</i></p>
