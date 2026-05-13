# Distributed 5G Standalone (SA) Network Architecture 

![5G](https://img.shields.io/badge/Network-5G_Standalone-blue)
![Open5GS](https://img.shields.io/badge/Core-Open5GS-brightgreen)
![srsRAN](https://img.shields.io/badge/RAN-srsRAN_5G-orange)
![ZeroTier](https://img.shields.io/badge/VPN-ZeroTier-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

##  Abstract
This repository details the architectural design, deployment, and systematic troubleshooting of a fully virtualized, distributed **5G Standalone (SA)** network. By utilizing **Open5GS** for the Core Network and **srsRAN 5G** for the Radio Access Network (RAN), this project successfully demonstrates end-to-end `N2 (NG-C)` control plane integration across disparate physical host machines via an encrypted **ZeroTier VPN tunnel**.

Instead of relying on conventional single-machine `localhost` simulations, we implemented a **Multi-Node Topology** to reflect real-world telecommunication challenges and bypass physical hardware (SDR) constraints using the ZeroMQ (ZMQ) library.

---

## 🏗️ System Architecture & Interfaces
Our distributed architecture segregates the Core Network and Radio Access Network across different physical machines:

* **Node A (5G Core Network):** Powered by Open5GS (AMF, SMF, UPF). Acts as the brain and data router of the network.
* **Node B (Radio Access Network):** Powered by srsRAN 5G. Configured with an O-RAN compliant CU-CP split architecture schema.
* **The Bridge (ZeroTier VPN):** End-to-End Layer 3 routing bypassing strict NAT/Firewall rules.

### 📡 Communication Interfaces:
* **N2 (NG-C):** Control-plane bridge between gNB and AMF (SCTP Protocol).
* **N3 (NG-U):** User-plane data transfer between gNB and UPF (GTP-U Protocol).
* **Uu (Air Interface):** Emulated RF connection using ZeroMQ (TCP 2000/2001).

*(Buraya o çok şık olan 3GPP mimari şemanızı -Figure 1- ekleyin: `![Architecture](images/architecture.png)`)*

---

##  Key Engineering Challenges & Root-Cause Analysis
This project wasn't just about successful deployment; it involved rigorous troubleshooting of complex virtualization and network bottlenecks:

### 1. ZMQ Race Condition (Loss of Synchronization)
* **Symptom:** Virtual phone (UE) locked in an `Attaching UE...` loop. Wireshark captured a continuous TCP `[RST, ACK]` loop on the ZMQ interface.
* **Root-Cause:** Microsecond latencies (jitter) introduced by the virtualization layer disrupted the strict timing required by the ZMQ DSP emulation.
* **Engineering Approach:** We applied low-level OS optimizations, including hardware-level core isolation (`taskset`) and assigning real-time FIFO priority to the processes (`chrt`), alongside reducing channel bandwidth to 5 MHz to mitigate CPU contention.

### 2. O-RAN Architecture Adaptation & Version Downgrade
* Rewrote the deprecated monolithic `gnb` config to a modern CU/DU split architecture to successfully parse AMF parameters.
* Identified a 1T1R antenna MIMO enforcement bug in the srsRAN `master` branch and strategically downgraded to the stable `release_23_11` to ensure system stability.

---

##  The Engineering Team
This distributed system was designed and integrated collaboratively:
* **Ahmad Mammadli** - 5G Core Network, Subscriber Provisioning (SIM), and VPN Management. [GitHub Profile](Link)
* **Aybüke Canöz** - Radio Access Network (gNB), UE Deployment, ZMQ Emulation, and Packet-Level Network Analysis. [GitHub Profile](Link)
