# Simple Measurement of UPF Performance 10
This describes simple performance measurements of several open source UPFs by using the traffic generator [TRex](https://github.com/cisco-system-traffic-generator/trex-core) as the performance measurement tool and [Simple PFCP Client](https://github.com/s5uishida/simple_pfcp_client) as the PFCP simulator.
This was measured on the VMs on Proxmox VE.
For other measurement results, please see [Performance Measurement](https://github.com/s5uishida/sample_config_misc_for_mobile_network#performance_measurement).

**Note. Performance measurement results are highly dependent on the measurement conditions. These results are only examples of results under certain measurement conditions.
And this is a very simple measurement, and according to [this comment](https://github.com/open5gs/open5gs/discussions/1780#discussioncomment-10853290), it doesn't seem to make much sense to measure between VMs. I hope it will serve as a reference for a simple configuration when measuring on real devices.**

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Simple Overview of UPF Performance Measurements](#overview)
- [Changes in configuration files of Simple PFCP Client, TRex and UPFs](#changes)
  - [Changes in configuration files of Simple PFCP Client](#changes_pfcp)
  - [Changes in configuration files of TRex](#changes_trex)
  - [Changes in configuration files of UPFs](#changes_up)
    - [a-1. Changes in configuration files of Open5GS 5GC UPF (TUN)](#changes_up_a1)
    - [a-2. Changes in configuration files of Open5GS 5GC UPF (TAP)](#changes_up_a2)
    - [b. Changes in configuration files of free5GC 5GC UPF](#changes_up_b)
    - [c. Changes in configuration files of UPG-VPP](#changes_up_c)
    - [d. Changes in configuration files of eUPF](#changes_up_d)
    - [e-1. Changes in configuration files of OAI-CN5G-UPF (Simple Switch)](#changes_up_e1)
    - [e-2. Changes in configuration files of OAI-CN5G-UPF (eBPF/XDP)](#changes_up_e2)
- [Network settings of TRex and UPFs](#network_settings)
  - [Network settings of TRex](#network_settings_trex)
  - [a-1. Network settings of Open5GS 5GC UPF (TUN)](#network_settings_up_a1)
  - [a-2. Network settings of Open5GS 5GC UPF (TAP)](#network_settings_up_a2)
  - [b. Network settings of free5GC 5GC UPF](#network_settings_up_b)
  - [c. Network settings of UPG-VPP](#network_settings_up_c)
  - [d. Network settings of eUPF](#network_settings_up_d)
  - [e-1. Network settings of OAI-CN5G-UPF (Simple Switch)](#network_settings_up_e1)
  - [e-2. Network settings of OAI-CN5G-UPF (eBPF/XDP)](#network_settings_up_e2)
- [Build Simple PFCP Client, TRex and UPFs](#build)
- [Run Simple PFCP Client, TRex and UPFs](#run)
  - [Run UPFs](#run_up)
    - [a-1. Run Open5GS 5GC UPF (TUN)](#run_up_a1)
    - [a-2. Run Open5GS 5GC UPF (TAP)](#run_up_a2)
    - [b. Run free5GC 5GC UPF](#run_up_b)
    - [c. Run UPG-VPP](#run_up_c)
    - [d. Run eUPF](#run_up_d)
    - [e-1. Run OAI-CN5G-UPF (Simple Switch)](#run_up_e1)
    - [e-2. Run OAI-CN5G-UPF (eBPF/XDP)](#run_up_e2)
  - [Run Simple PFCP Client](#run_pfcp)
  - [Run TRex](#run_trex)
- [Measure UPF Performance](#measure)
- [Results](#results)
  - [Load measurement](#load_measurement)
  - [Latency measurement](#latency_measurement)
  - [Summary](#summary)
  - [Performance of N6 interface only](#n6_performance)
- [Changelog (summary)](#changelog)

---

<a id="overview"></a>

## Simple Overview of UPF Performance Measurements

I will easily measure the performance of several open source UPFs by using TRex as the traffic generator and Simple PFCP Client as the PFCP simulator.
**Note that this configuration is implemented with Proxmox VE VMs.**

The following minimum configuration was set as a condition.
- One PFCP client, TRex and DUT (UPF)

The built simulation environment is as follows.

<img src="./images/network-overview.png" title="./images/network-overview.png" width=700px></img>

Simple PFCP Client, TRex used are as follows.
- Simple PFCP Client (2026.12.28) - https://github.com/s5uishida/simple_pfcp_client
- TRex v3.08 (2025.11.05) - https://github.com/cisco-system-traffic-generator/trex-core
- Scapy v2.8.0 (2026.11.12) - https://github.com/secdev/scapy

The UPFs used are as follows.
- Open5GS v2.8.0 (2026.12.27) - https://github.com/open5gs/open5gs
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://github.com/free5gc/go-upf  
  gtp5g v0.10.3 (2026.08.04) - https://github.com/free5gc/gtp5g
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/travelping/upg-vpp
- eUPF v0.7.2 (2026.10.30) - https://github.com/edgecomllc/eupf
- OAI-CN5G-UPF v2.2.1 (2026.12.21) - https://github.com/openairinterface/oai-cn5g-upf

Each VMs are as follows.  
| VM | SW & Role | IP address | OS | CPU | Mem | HDD |
| --- | --- | --- | --- | --- | --- | --- |
| VM1 | Simple PFCP Client | 192.168.0.111/24 | Ubuntu 24.04 | 1 | 1GB | 10GB |
| VM-TG | TRex<br>Traffic Generator | 192.168.0.131/24 | Ubuntu 24.04 | 3 | 8GB | 10GB |
| **VM-DUT** | **each UPF DUT<br>(Device Under Test)** | **192.168.0.151/24** | **Ubuntu 24.04<br>or 26.04** | **2** | **8GB** | **20GB** |

**Each VM-DUT(UPFs) are as follows.**
| # | SW / *packet processing* | Date | Commit | OS |
| --- | --- | --- | --- | --- |
| a | Open5GS UPF v2.8.0<br>***user space*** | 2026.12.27 | `ea470c9482cce0df3f29db458289590dda70a75e` | Ubuntu 26.04 |
| b | free5GC UPF<br>(go-upf) v1.4.0<br>***kernel module*** | 2026.12.24 | `475e0b8865aa14ac603e5b18a9acadf693c40fe6` | Ubuntu 26.04 |
| c | UPG-VPP v1.13.0<br>***DPDK/VPP*** | 2024.03.25 | `dfdf64000566d35955d7c180720ff66086bd3572` | Ubuntu 24.04 |
| d | eUPF v0.7.2<br>***eBPF/XDP*** | 2026.10.30 | `758ad14f6d350dafc2ff24b8bdcef3114415dfe6` | Ubuntu 26.04 |
| e | OAI-CN5G-UPF v2.2.1<br>***eBPF/XDP*** | 2026.12.21 | `ed7ffc9573946b923feaccac9b81ec759fd9b16c` | Ubuntu 24.04 |

The network interfaces of each VM except VM-DUT are as follows.
| VM | Device | Model | Linux Bridge | IP address | Interface |
| --- | --- | --- | --- | --- | --- |
| VM1 | ens18 | VirtIO | vmbr1 | 10.0.0.111/24 | (NAPT NW) |
| | ens19 | VirtIO | mgbr0 | 192.168.0.111/24 | (Mgmt NW) |
| | ens20 | VirtIO | vmbr4 | 192.168.14.111/24 | N4 |
| VM-TG | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~  | ~~10.0.0.131/24~~ | ~~(NAPT NW)~~ ***down*** |
| | ens19 | VirtIO | mgbr0 | 192.168.0.131/24 | (Mgmt NW) |
| | ens20 | VirtIO | vmbr3 | 192.168.13.131/24 | N3 ***(Under DPDK by uio_pci_generic)*** |
| | ens21 | VirtIO | vmbr6 | 192.168.16.152/24 | N6 ***(Under DPDK by uio_pci_generic)*** |

**The network interfaces of each VM-DUT(UPFs) are as follows.**
| # | SW | Device | Model | Linux Bridge | IP address | Interface |
| --- | --- | --- | --- | --- | --- | --- |
| a | Open5GS UPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 |
| b | free5GC UPF<br>(go-upf) | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 |
| c | UPG-VPP | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(Under DPDK by vfio-pci)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 ***(Under DPDK by vfio-pci)*** |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(Under DPDK by vfio-pci)*** |
| d | eUPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(XDP)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(XDP)*** |
| e | OAI-CN5G-UPF | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** |
| | | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) |
| | | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 ***(XDP)*** |
| | | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 |
| | | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 ***(XDP)*** |

Linux Bridges of Proxmox VE are as follows.
| Linux Bridge | Network CIDR | Interface |
| --- | --- | --- |
| vmbr1 | 10.0.0.0/24 | NAPT NW |
| mgbr0 | 192.168.0.0/24 | Mgmt NW |
| vmbr3 | 192.168.13.0/24 | N3 |
| vmbr4 | 192.168.14.0/24 | N4 |
| vmbr6 | 192.168.16.0/24 | N6 |

UE IP address and TEID are as follows.
| UE IP address | UpLink TEID | DownLink TEID |
| --- | --- | --- |
| 10.45.0.2/24 | 0x00000001 | 0x00000002 |

<a id="changes"></a>

## Changes in configuration files of Simple PFCP Client, TRex and UPFs

Please refer to the following for building Simple PFCP Client, TRex and UPFs respectively.
- Simple PFCP Client (2026.12.28) - https://github.com/s5uishida/simple_pfcp_client
- TRex v3.08 (2025.11.05) - https://github.com/s5uishida/install_trex
- Open5GS v2.8.0 (2026.12.27) - https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://free5gc.org/guide/
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/s5uishida/install_vpp_upf_dpdk
- eUPF v0.7.2 (2026.10.30) - https://github.com/s5uishida/install_eupf
- OAI-CN5G-UPF v2.2.1 (2026.12.21) - https://github.com/s5uishida/install_oai_upf

<a id="changes_pfcp"></a>

### Changes in configuration files of Simple PFCP Client

See [here](https://github.com/s5uishida/simple_pfcp_client#set_param) for the original file.

- `/root/pfcp_request.py`  
There is no change.

<a id="changes_trex"></a>

### Changes in configuration files of TRex

See [here](https://github.com/s5uishida/install_trex#config) for the original file.

- `/etc/trex_cfg.yaml`  
There is no change.

See [here](https://github.com/s5uishida/install_trex#load_profile) for the original load profiles.

- `/opt/trex/stl/gtp_1pkt_simple.py` for UpLink  
There is no change.

- `/opt/trex/stl/udp_1pkt_simple.py` for DownLink  
There is no change.

See [here](https://github.com/s5uishida/install_trex#latency_profile) for the original latency profiles.

- `/opt/trex/stl/gtp_latency_1pkt_simple.py` for UpLink  
There is no change.

- `/opt/trex/stl/udp_latency_1pkt_simple.py` for DownLink  
There is no change.

<a id="changes_up"></a>

### Changes in configuration files of UPFs

<a id="changes_up_a1"></a>

#### a-1. Changes in configuration files of Open5GS 5GC UPF (TUN)

- `open5gs/install/etc/open5gs/upf.yaml`
```diff
--- upf.yaml.orig       2024-05-02 19:52:00.000000000 +0900
+++ upf.yaml        2024-05-19 12:38:00.000000000 +0900
@@ -11,18 +11,18 @@
 upf:
   pfcp:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.14.151
     client:
 #      smf:     #  UPF PFCP Client try to associate SMF PFCP Server
 #        - address: 127.0.0.4
   gtpu:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.13.151
   session:
     - subnet: 10.45.0.0/16
       gateway: 10.45.0.1
-    - subnet: 2001:db8:cafe::/48
-      gateway: 2001:db8:cafe::1
+      dnn: internet
+      dev: ogstun
   metrics:
     server:
       - address: 127.0.0.7
```

<a id="changes_up_a2"></a>

#### a-2. Changes in configuration files of Open5GS 5GC UPF (TAP)

- `open5gs/install/etc/open5gs/upf.yaml`
```diff
--- upf.yaml.orig       2024-05-02 19:52:00.000000000 +0900
+++ upf.yaml        2024-09-23 14:00:20.724467385 +0900
@@ -11,18 +11,18 @@
 upf:
   pfcp:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.14.151
     client:
 #      smf:     #  UPF PFCP Client try to associate SMF PFCP Server
 #        - address: 127.0.0.4
   gtpu:
     server:
-      - address: 127.0.0.7
+      - address: 192.168.13.151
   session:
     - subnet: 10.45.0.0/16
       gateway: 10.45.0.1
-    - subnet: 2001:db8:cafe::/48
-      gateway: 2001:db8:cafe::1
+      dnn: internet
+      dev: ogstap
   metrics:
     server:
       - address: 127.0.0.7
```

<a id="changes_up_b"></a>

#### b. Changes in configuration files of free5GC 5GC UPF

- `go-upf/upfcfg.yaml`
```diff
--- upfcfg.yaml.orig    2024-10-14 04:53:12.341028732 +0900
+++ upfcfg.yaml 2024-10-14 06:11:36.636303534 +0900
@@ -4,8 +4,8 @@
 # PFCP Configuration
 # The listen IP and nodeID of the N4 interface on this UPF (Can't set to 0.0.0.0)
 pfcp:
-  addr: 127.0.0.8   # IP addr for listening
-  nodeID: 127.0.0.8 # External IP or FQDN can be reached
+  addr: 192.168.14.151   # IP addr for listening
+  nodeID: 192.168.14.151 # External IP or FQDN can be reached
   retransTimeout: 1s # retransmission timeout
   maxRetrans: 3 # the max number of retransmission
 
@@ -18,7 +18,7 @@
   # If you bind to a specific IP, ensure SMF uses the same IP in its N3 configuration.
   # If you bind to all (0.0.0.0), SMF can use any of the available UPF IPs, but do not use 0.0.0.0 in SMF.
   ifList:
-    - addr: 127.0.0.8
+    - addr: 192.168.13.151
       type: N3
       # name: upf.5gc.nctu.me
       # ifname: gtpif
@@ -28,9 +28,7 @@
 # List of Data Network Names (DNN) supported by this UPF.
 dnnList:
   - dnn: internet # Data Network Name
-    cidr: 10.60.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
-  - dnn: internet # Data Network Name
-    cidr: 10.61.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
+    cidr: 10.45.0.0/16 # Classless Inter-Domain Routing for assigned IPv4 pool of UE
     # natifname: eth0
 
 # Logging Configuration
```

<a id="changes_up_c"></a>

#### c. Changes in configuration files of UPG-VPP

See [here](https://github.com/s5uishida/install_vpp_upf_dpdk#conf) for the original files.

- `upg-vpp/startup.conf`  
There is no change.

- `upg-vpp/init.conf`  
There is no change.

<a id="changes_up_d"></a>

#### d. Changes in configuration files of eUPF

See [here](https://github.com/s5uishida/install_eupf#create-configuration-file) for the original file.

- `eupf/config.yml`  
There is no change.

<a id="changes_up_e1"></a>

#### e-1. Changes in configuration files of OAI-CN5G-UPF (Simple Switch)

See [here](https://github.com/s5uishida/install_oai_upf#conf) for the original file.
And change this `config.yaml` to apply [Simple Switch mode](https://github.com/s5uishida/install_oai_upf#ss_conf).
Additionally, to prevent performance degradation, change the log level like [this](https://github.com/s5uishida/install_oai_upf#performance).

- `openair-upf/config.yaml`

<a id="changes_up_e2"></a>

#### e-2. Changes in configuration files of OAI-CN5G-UPF (eBPF/XDP)

See [here](https://github.com/s5uishida/install_oai_upf#conf) for the original file.

- `openair-upf/config.yaml`  
There is no change.

<a id="network_settings"></a>

## Network settings of TRex and UPFs

<a id="network_settings_trex"></a>

### Network settings of TRex

Set the OS kernel parameter according to [this](https://github.com/s5uishida/install_trex#set_param).

<a id="network_settings_up_a1"></a>

### a-1. Network settings of Open5GS 5GC UPF (TUN)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```
Then, configure the TUNnel interface.
```
# ip tuntap add name ogstun mode tun
# ip addr add 10.45.0.1/16 dev ogstun
# ip link set ogstun up
```

<a id="network_settings_up_a2"></a>

### a-2. Network settings of Open5GS 5GC UPF (TAP)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```
Then, configure the TAP interface.
```
# ip tuntap add name ogstap mode tap
# ip addr add 10.45.0.1/16 dev ogstap
# ip link set ogstap up
```

<a id="network_settings_up_b"></a>

### b. Network settings of free5GC 5GC UPF

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_c"></a>

### c. Network settings of UPG-VPP

See [this](https://github.com/s5uishida/install_vpp_upf_dpdk#setup_up).

<a id="network_settings_up_d"></a>

### d. Network settings of eUPF

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_e1"></a>

### e-1. Network settings of OAI-CN5G-UPF (Simple Switch)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="network_settings_up_e2"></a>

### e-2. Network settings of OAI-CN5G-UPF (eBPF/XDP)

First, enable IPv4 Forwarding.
```
# sysctl -w net.ipv4.ip_forward=1
```
Next, down the interface `ens18` of the VM-DUT to delete default GW.
```
# ip link set dev ens18 down
```

<a id="build"></a>

## Build Simple PFCP Client, TRex and UPFs

Please refer to the following for building Simple PFCP Client, TRex and UPFs respectively.
- Simple PFCP Client (2026.12.28) - https://github.com/s5uishida/simple_pfcp_client
- TRex v3.08 (2026.12.28) - https://github.com/s5uishida/install_trex
- Open5GS v2.8.0 (2026.12.27) - https://github.com/s5uishida/install_open5gs_upf
- free5GC UPF (go-upf) v1.4.0 (2026.12.24) - https://github.com/s5uishida/install_goupf
- UPG-VPP v1.13.0 (2024.03.25) - https://github.com/s5uishida/install_vpp_upf_dpdk
- eUPF v0.7.2 (2026.10.30) - https://github.com/s5uishida/install_eupf
- OAI-CN5G-UPF v2.2.1 (2026.12.21) - https://github.com/s5uishida/install_oai_upf

<a id="run"></a>

## Run Simple PFCP Client, TRex and UPFs

First run each UPF, then Simple PFCP Client and TRex last.
Each UPF uses the same IP address, so start only the UPF you want to measure.

<a id="run_up"></a>

### Run UPFs

<a id="run_up_a1"></a>

#### a-1. Run Open5GS 5GC UPF (TUN)

Please use the configuration files changed for TUN interface.
```
# cd open5gs
# ./install/bin/open5gs-upfd
```

<a id="run_up_a2"></a>

#### a-2. Run Open5GS 5GC UPF (TAP)

Please use the configuration files changed for TAP interface.
```
# cd open5gs
# ./install/bin/open5gs-upfd
```

<a id="run_up_b"></a>

#### b. Run free5GC 5GC UPF

```
# cd go-upf
# ./upf -c upfcfg.yaml
```

<a id="run_up_c"></a>

#### c. Run UPG-VPP

See [this](https://github.com/s5uishida/install_vpp_upf_dpdk#run).

<a id="run_up_d"></a>

#### d. Run eUPF

See [this](https://github.com/s5uishida/install_eupf#run).

<a id="run_up_e1"></a>

#### e-1. Run OAI-CN5G-UPF (Simple Switch)

See [this](https://github.com/s5uishida/install_oai_upf#run).

<a id="run_up_e2"></a>

#### e-2. Run OAI-CN5G-UPF (eBPF/XDP)

See [this](https://github.com/s5uishida/install_oai_upf#run).

<a id="run_pfcp"></a>

### Run Simple PFCP Client

See [this](https://github.com/s5uishida/simple_pfcp_client#run).

<a id="run_trex"></a>

### Run TRex

Please refer to [this](https://github.com/s5uishida/install_trex#run) to run TRex.

<a id="measure"></a>

## Measure UPF Performance

Please see below for methods for measuring UpLink and DownLink performances.
- [UpLink measurement](https://github.com/s5uishida/install_trex#ul_measurement)
- [DownLink measurement](https://github.com/s5uishida/install_trex#dl_measurement)

<a id="results"></a>

## Results

In this measurement, the UDP payload size is set to 1400 bytes.

<a id="load_measurement"></a>

### Load measurement

| # | UPF / Date | UpLink<br>Gbps | <br>Kpps | (VM-TG)<br>CPU%[1] | DownLink<br>Gbps | <br>Kpps | (VM-TG)<br>CPU%[1] |
| --- | --- | --- | --- | --- | --- | --- | --- |
| a-1 | Open5GS UPF v2.8.0 (TUN)<br>2026.12.27 | Tx:2.35<br>Rx:1.8 | Tx:196.87<br>Rx:155.82 | 1.33 | Tx:2.3<br>Rx:1.92 | Tx:198.58<br>Rx:161.67 | 1.52 |
| a-2 | Open5GS UPF v2.8.0 (TAP)<br>2026.12.27 | Tx:2.34<br>Rx:1.97 | Tx:196.01<br>Rx:170.19 | 1.61 | Tx:2.3<br>Rx:2.04 | Tx:198.49<br>Rx:172.2 | 1.99 |
| b | free5GC UPF v1.4.0<br>2026.12.24 | Tx:5.61<br>Rx:5.29 | Tx:470.71<br>Rx:457.35 | 3.23 | Tx:5.55<br>Rx:4.29 | Tx:480.04<br>Rx:360.73 | 3.38 |
| c | UPG-VPP v1.13.0<br>2024.03.25 | Tx:9.61<br>Rx:8.56 | Tx:806.25<br>Rx:739.58 | 60.1 | Tx:9.37<br>Rx:9.32 | Tx:809.75<br>Rx:785.96 | 49.98 |
| d | eUPF v0.7.2 (native mode)<br>2026.11.30 | Tx:10.84<br>Rx:10.25 | Tx:909.31<br>Rx:885.68 | 45.71 | Tx:10.81<br>Rx:10.37 | Tx:934.54<br>Rx:869.85 | 47.66 |
| e-1 | OAI-CN5G-UPF v2.2.1<br>(Simple Switch)<br>2026.12.21 | Tx:3.33<br>Rx:2.72 | Tx:279.61<br>Rx:235.26 | 1.85 | Tx:4.57<br>Rx:3.42 | Tx:394.96<br>Rx:286.77 | 3.31 |
| e-2 | OAI-CN5G-UPF v2.2.1<br>(eBPF/XDP)<br>2026.12.21 | Tx:11.01<br>Rx:10.29 | Tx:923.66<br>Rx:889.7 | 34.28 | Tx:10.46<br>Rx:10.21 | Tx:904.51<br>Rx:856.69 | 37.58 |

1. CPU load - per core of TRex VM (VM-TG). In this case only one core is used.

<details><summary>a-1. logs for Open5GS UPF v2.8.0 (TUN)</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 200kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 2.35 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 2.38 Gbps                      
cpu_util.    : 1.33% @ 1 cores (1 per dual port)          total_rx     : 1.8 Gbps                       
rx_cpu_util. : 0.19% / 155.82 Kpps                        total_pps    : 196.87 Kpps                    
async_util.  : 0% / 10.85 bps                             drop_rate    : 544.18 Mbps                    
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |             1.33% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |         2.35 Gbps |        182.18 bps |         2.35 Gbps 
Tx bps L1  |         2.38 Gbps |        261.39 bps |         2.38 Gbps 
Tx pps     |       196.87 Kpps |           0.5 pps |       196.87 Kpps 
Line Util. |            1.19 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |          1.8 Gbps |          1.8 Gbps 
Rx pps     |             0 pps |       155.82 Kpps |       155.82 Kpps 
----       |                   |                   |                   
opackets   |           1231400 |                 1 |           1231401 
ipackets   |                 0 |           1029559 |           1029559 
obytes     |        1834786000 |                46 |        1834786046 
ibytes     |                 0 |        1488740914 |        1488740914 
tx-pkts    |        1.23 Mpkts |            1 pkts |        1.23 Mpkts 
rx-pkts    |            0 pkts |        1.03 Mpkts |        1.03 Mpkts 
tx-bytes   |           1.83 GB |              46 B |           1.83 GB 
rx-bytes   |               0 B |           1.49 GB |           1.49 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  -

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 200kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 2.3 Gbps                       
version      : STL @ v3.08                                total_tx_L1  : 2.33 Gbps                      
cpu_util.    : 1.52% @ 1 cores (1 per dual port)          total_rx     : 1.92 Gbps                      
rx_cpu_util. : 0.19% / 161.67 Kpps                        total_pps    : 198.58 Kpps                    
async_util.  : 0% / 8.01 bps                              drop_rate    : 380.48 Mbps                    
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |             1.52% |                   
--         |                   |                   |                   
Tx bps L2  |         91.09 bps |          2.3 Gbps |          2.3 Gbps 
Tx bps L1  |        130.69 bps |         2.33 Gbps |         2.33 Gbps 
Tx pps     |          0.25 pps |       198.58 Kpps |       198.58 Kpps 
Line Util. |               0 % |            1.16 % |                   
---        |                   |                   |                   
Rx bps     |         1.92 Gbps |             0 bps |         1.92 Gbps 
Rx pps     |       161.67 Kpps |             0 pps |       161.67 Kpps 
----       |                   |                   |                   
opackets   |                 1 |           1605064 |           1605065 
ipackets   |           1349122 |                 0 |           1349122 
obytes     |                46 |        2320922544 |        2320922590 
ibytes     |        1999397368 |                 0 |        1999397368 
tx-pkts    |            1 pkts |        1.61 Mpkts |        1.61 Mpkts 
rx-pkts    |        1.35 Mpkts |            0 pkts |        1.35 Mpkts 
tx-bytes   |              46 B |           2.32 GB |           2.32 GB 
rx-bytes   |              2 GB |               0 B |              2 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  -

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>a-2. logs for Open5GS UPF v2.8.0 (TAP)</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 200kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 2.34 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 2.37 Gbps                      
cpu_util.    : 1.61% @ 1 cores (1 per dual port)          total_rx     : 1.97 Gbps                      
rx_cpu_util. : 0.11% / 170.19 Kpps                        total_pps    : 196.01 Kpps                    
async_util.  : 0% / 9.57 bps                              drop_rate    : 367.69 Mbps                    
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |             1.61% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |         2.34 Gbps |        182.18 bps |         2.34 Gbps 
Tx bps L1  |         2.37 Gbps |        261.39 bps |         2.37 Gbps 
Tx pps     |       196.01 Kpps |           0.5 pps |       196.01 Kpps 
Line Util. |            1.18 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |         1.97 Gbps |         1.97 Gbps 
Rx pps     |             0 pps |       170.19 Kpps |       170.19 Kpps 
----       |                   |                   |                   
opackets   |           1311760 |                 1 |           1311761 
ipackets   |                 0 |           1073831 |           1073831 
obytes     |        1954522400 |                46 |        1954522446 
ibytes     |                 0 |        1552758226 |        1552758226 
tx-pkts    |        1.31 Mpkts |            1 pkts |        1.31 Mpkts 
rx-pkts    |            0 pkts |        1.07 Mpkts |        1.07 Mpkts 
tx-bytes   |           1.95 GB |              46 B |           1.95 GB 
rx-bytes   |               0 B |           1.55 GB |           1.55 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  \

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 200kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 2.3 Gbps                       
version      : STL @ v3.08                                total_tx_L1  : 2.33 Gbps                      
cpu_util.    : 1.99% @ 1 cores (1 per dual port)          total_rx     : 2.04 Gbps                      
rx_cpu_util. : 0.25% / 172.2 Kpps                         total_pps    : 198.49 Kpps                    
async_util.  : 0% / 10.35 bps                             drop_rate    : 254.49 Mbps                    
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |             1.99% |                   
--         |                   |                   |                   
Tx bps L2  |         91.09 bps |          2.3 Gbps |          2.3 Gbps 
Tx bps L1  |        130.69 bps |         2.33 Gbps |         2.33 Gbps 
Tx pps     |          0.25 pps |       198.49 Kpps |       198.49 Kpps 
Line Util. |               0 % |            1.16 % |                   
---        |                   |                   |                   
Rx bps     |         2.04 Gbps |             0 bps |         2.04 Gbps 
Rx pps     |        172.2 Kpps |             0 pps |        172.2 Kpps 
----       |                   |                   |                   
opackets   |                 1 |           1556633 |           1556634 
ipackets   |           1297003 |                 0 |           1297003 
obytes     |                46 |        2250891318 |        2250891364 
ibytes     |        1922157010 |                 0 |        1922157010 
tx-pkts    |            1 pkts |        1.56 Mpkts |        1.56 Mpkts 
rx-pkts    |         1.3 Mpkts |            0 pkts |         1.3 Mpkts 
tx-bytes   |              46 B |           2.25 GB |           2.25 GB 
rx-bytes   |           1.92 GB |               0 B |           1.92 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  /

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>b. logs for free5GC UPF v1.4.0</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 500kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 5.61 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 5.69 Gbps                      
cpu_util.    : 3.23% @ 1 cores (1 per dual port)          total_rx     : 5.29 Gbps                      
rx_cpu_util. : 1.39% / 457.35 Kpps                        total_pps    : 470.71 Kpps                    
async_util.  : 0% / 7.38 bps                              drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |             3.23% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |         5.61 Gbps |             0 bps |         5.61 Gbps 
Tx bps L1  |         5.69 Gbps |             0 bps |         5.69 Gbps 
Tx pps     |       470.71 Kpps |             0 pps |       470.71 Kpps 
Line Util. |            2.84 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |         5.29 Gbps |         5.29 Gbps 
Rx pps     |             0 pps |       457.35 Kpps |       457.35 Kpps 
----       |                   |                   |                   
opackets   |           2351224 |                 0 |           2351224 
ipackets   |                 0 |           2275905 |           2275905 
obytes     |        3503323760 |                 0 |        3503323760 
ibytes     |                 0 |        3290958630 |        3290958630 
tx-pkts    |        2.35 Mpkts |            0 pkts |        2.35 Mpkts 
rx-pkts    |            0 pkts |        2.28 Mpkts |        2.28 Mpkts 
tx-bytes   |            3.5 GB |               0 B |            3.5 GB 
rx-bytes   |               0 B |           3.29 GB |           3.29 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  |

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 500kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 5.55 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 5.63 Gbps                      
cpu_util.    : 3.38% @ 1 cores (1 per dual port)          total_rx     : 4.29 Gbps                      
rx_cpu_util. : 0.72% / 360.73 Kpps                        total_pps    : 480.04 Kpps                    
async_util.  : 0% / 8.53 bps                              drop_rate    : 1.26 Gbps                      
total_cps.   : 0 cps                                      queue_full   : 0 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |             3.38% |                   
--         |                   |                   |                   
Tx bps L2  |             0 bps |         5.55 Gbps |         5.55 Gbps 
Tx bps L1  |             0 bps |         5.63 Gbps |         5.63 Gbps 
Tx pps     |             0 pps |       480.04 Kpps |       480.04 Kpps 
Line Util. |               0 % |            2.81 % |                   
---        |                   |                   |                   
Rx bps     |         4.29 Gbps |             0 bps |         4.29 Gbps 
Rx pps     |       360.73 Kpps |             0 pps |       360.73 Kpps 
----       |                   |                   |                   
opackets   |                 0 |           2857417 |           2857417 
ipackets   |           2242544 |                 0 |           2242544 
obytes     |                 0 |        4131824982 |        4131824982 
ibytes     |        3332420384 |                 0 |        3332420384 
tx-pkts    |            0 pkts |        2.86 Mpkts |        2.86 Mpkts 
rx-pkts    |        2.24 Mpkts |            0 pkts |        2.24 Mpkts 
tx-bytes   |               0 B |           4.13 GB |           4.13 GB 
rx-bytes   |           3.33 GB |               0 B |           3.33 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  /

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>c. logs for UPG-VPP v1.13.0</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 9.61 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 9.74 Gbps                      
cpu_util.    : 60.1% @ 1 cores (1 per dual port)          total_rx     : 8.56 Gbps                      
rx_cpu_util. : 1.99% / 739.58 Kpps                        total_pps    : 806.25 Kpps                    
async_util.  : 0% / 13.32 bps                             drop_rate    : 1.06 Gbps                      
total_cps.   : 0 cps                                      queue_full   : 3,376,475 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |             60.1% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |         9.61 Gbps |             0 bps |         9.61 Gbps 
Tx bps L1  |         9.74 Gbps |             0 bps |         9.74 Gbps 
Tx pps     |       806.25 Kpps |             0 pps |       806.25 Kpps 
Line Util. |            4.87 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |         8.56 Gbps |         8.56 Gbps 
Rx pps     |             0 pps |       739.58 Kpps |       739.58 Kpps 
----       |                   |                   |                   
opackets   |           4305076 |                 0 |           4305076 
ipackets   |                 0 |           3780941 |           3780941 
obytes     |        6414563240 |                 0 |        6414563240 
ibytes     |                 0 |        5467240686 |        5467240686 
tx-pkts    |        4.31 Mpkts |            0 pkts |        4.31 Mpkts 
rx-pkts    |            0 pkts |        3.78 Mpkts |        3.78 Mpkts 
tx-bytes   |           6.41 GB |               0 B |           6.41 GB 
rx-bytes   |               0 B |           5.47 GB |           5.47 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  |

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 9.37 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 9.5 Gbps                       
cpu_util.    : 49.98% @ 1 cores (1 per dual port)         total_rx     : 9.32 Gbps                      
rx_cpu_util. : 1.74% / 785.95 Kpps                        total_pps    : 809.75 Kpps                    
async_util.  : 0% / 14.82 bps                             drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 2,711,827 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |            49.98% |                   
--         |                   |                   |                   
Tx bps L2  |             0 bps |         9.37 Gbps |         9.37 Gbps 
Tx bps L1  |             0 bps |          9.5 Gbps |          9.5 Gbps 
Tx pps     |             0 pps |       809.75 Kpps |       809.75 Kpps 
Line Util. |               0 % |            4.75 % |                   
---        |                   |                   |                   
Rx bps     |         9.32 Gbps |             0 bps |         9.32 Gbps 
Rx pps     |       785.96 Kpps |             0 pps |       785.96 Kpps 
----       |                   |                   |                   
opackets   |                 0 |           3624560 |           3624560 
ipackets   |           3461618 |                 0 |           3461618 
obytes     |                 0 |        5241113760 |        5241113760 
ibytes     |        5130117876 |                 0 |        5130117876 
tx-pkts    |            0 pkts |        3.62 Mpkts |        3.62 Mpkts 
rx-pkts    |        3.46 Mpkts |            0 pkts |        3.46 Mpkts 
tx-bytes   |               0 B |           5.24 GB |           5.24 GB 
rx-bytes   |           5.13 GB |               0 B |           5.13 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  -

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>d. logs for eUPF v0.7.2 (native mode)</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 10.84 Gbps                     
version      : STL @ v3.08                                total_tx_L1  : 10.98 Gbps                     
cpu_util.    : 45.71% @ 1 cores (1 per dual port)         total_rx     : 10.25 Gbps                     
rx_cpu_util. : 2.01% / 885.68 Kpps                        total_pps    : 909.31 Kpps                    
async_util.  : 0% / 10.64 bps                             drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 2,796,584 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |            45.71% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |        10.84 Gbps |             0 bps |        10.84 Gbps 
Tx bps L1  |        10.98 Gbps |             0 bps |        10.98 Gbps 
Tx pps     |       909.31 Kpps |             0 pps |       909.31 Kpps 
Line Util. |            5.49 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |        10.25 Gbps |        10.25 Gbps 
Rx pps     |             0 pps |       885.68 Kpps |       885.68 Kpps 
----       |                   |                   |                   
opackets   |           6500738 |                 0 |           6500738 
ipackets   |                 0 |           6241686 |           6241686 
obytes     |        9686099620 |                 0 |        9686099620 
ibytes     |                 0 |        9025477956 |        9025477956 
tx-pkts    |         6.5 Mpkts |            0 pkts |         6.5 Mpkts 
rx-pkts    |            0 pkts |        6.24 Mpkts |        6.24 Mpkts 
tx-bytes   |           9.69 GB |               0 B |           9.69 GB 
rx-bytes   |               0 B |           9.03 GB |           9.03 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  |

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 10.81 Gbps                     
version      : STL @ v3.08                                total_tx_L1  : 10.96 Gbps                     
cpu_util.    : 47.66% @ 1 cores (1 per dual port)         total_rx     : 10.37 Gbps                     
rx_cpu_util. : 2.37% / 869.88 Kpps                        total_pps    : 934.54 Kpps                    
async_util.  : 0% / 12.25 bps                             drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 2,603,801 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |            47.66% |                   
--         |                   |                   |                   
Tx bps L2  |             0 bps |        10.81 Gbps |        10.81 Gbps 
Tx bps L1  |             0 bps |        10.96 Gbps |        10.96 Gbps 
Tx pps     |             0 pps |       934.54 Kpps |       934.54 Kpps 
Line Util. |               0 % |            5.48 % |                   
---        |                   |                   |                   
Rx bps     |        10.37 Gbps |             0 bps |        10.37 Gbps 
Rx pps     |       869.85 Kpps |             0 pps |       869.85 Kpps 
----       |                   |                   |                   
opackets   |                 0 |           7241254 |           7241254 
ipackets   |           6726217 |                 0 |           6726217 
obytes     |                 0 |       10470853284 |       10470853284 
ibytes     |       10022063330 |                 0 |       10022063330 
tx-pkts    |            0 pkts |        7.24 Mpkts |        7.24 Mpkts 
rx-pkts    |        6.73 Mpkts |            0 pkts |        6.73 Mpkts 
tx-bytes   |               0 B |          10.47 GB |          10.47 GB 
rx-bytes   |          10.02 GB |               0 B |          10.02 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  /

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>e-1. logs for OAI-CN5G-UPF v2.2.1 (Simple Switch)</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 300kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 3.33 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 3.38 Gbps                      
cpu_util.    : 1.85% @ 1 cores (1 per dual port)          total_rx     : 2.72 Gbps                      
rx_cpu_util. : 0.19% / 235.26 Kpps                        total_pps    : 279.61 Kpps                    
async_util.  : 0% / 7.47 bps                              drop_rate    : 611.52 Mbps                    
total_cps.   : 0 cps                                      queue_full   : 2 pkts                         

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |             1.85% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |         3.33 Gbps |             0 bps |         3.33 Gbps 
Tx bps L1  |         3.38 Gbps |             0 bps |         3.38 Gbps 
Tx pps     |       279.61 Kpps |             0 pps |       279.61 Kpps 
Line Util. |            1.69 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |             0 bps |         2.72 Gbps |         2.72 Gbps 
Rx pps     |             0 pps |       235.26 Kpps |       235.26 Kpps 
----       |                   |                   |                   
opackets   |           1403229 |                 0 |           1403229 
ipackets   |                 0 |           1099337 |           1099337 
obytes     |        2090811210 |                 0 |        2090811210 
ibytes     |                 0 |        1589641302 |        1589641302 
tx-pkts    |         1.4 Mpkts |            0 pkts |         1.4 Mpkts 
rx-pkts    |            0 pkts |         1.1 Mpkts |         1.1 Mpkts 
tx-bytes   |           2.09 GB |               0 B |           2.09 GB 
rx-bytes   |               0 B |           1.59 GB |           1.59 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  \

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 400kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 4.57 Gbps                      
version      : STL @ v3.08                                total_tx_L1  : 4.63 Gbps                      
cpu_util.    : 3.31% @ 1 cores (1 per dual port)          total_rx     : 3.42 Gbps                      
rx_cpu_util. : 1.04% / 286.77 Kpps                        total_pps    : 394.96 Kpps                    
async_util.  : 0% / 23.67 bps                             drop_rate    : 1.15 Gbps                      
total_cps.   : 0 cps                                      queue_full   : 345 pkts                       

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |             3.31% |                   
--         |                   |                   |                   
Tx bps L2  |         91.09 bps |         4.57 Gbps |         4.57 Gbps 
Tx bps L1  |        130.69 bps |         4.63 Gbps |         4.63 Gbps 
Tx pps     |          0.25 pps |       394.96 Kpps |       394.96 Kpps 
Line Util. |               0 % |            2.32 % |                   
---        |                   |                   |                   
Rx bps     |         3.42 Gbps |             0 bps |         3.42 Gbps 
Rx pps     |       286.77 Kpps |             0 pps |       286.77 Kpps 
----       |                   |                   |                   
opackets   |                 2 |          10648384 |          10648386 
ipackets   |           6447516 |                 0 |           6447516 
obytes     |                92 |       15397563264 |       15397563356 
ibytes     |        9606795952 |                 0 |        9606795952 
tx-pkts    |            2 pkts |       10.65 Mpkts |       10.65 Mpkts 
rx-pkts    |        6.45 Mpkts |            0 pkts |        6.45 Mpkts 
tx-bytes   |              92 B |           15.4 GB |           15.4 GB 
rx-bytes   |           9.61 GB |               0 B |           9.61 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  -

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<details><summary>e-2. logs for OAI-CN5G-UPF v2.2.1 (eBPF/XDP)</summary>

**UpLink measurement**
```
start -f stl/gtp_1pkt_simple.py -p 0 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 11.01 Gbps                     
version      : STL @ v3.08                                total_tx_L1  : 11.16 Gbps                     
cpu_util.    : 34.28% @ 1 cores (1 per dual port)         total_rx     : 10.29 Gbps                     
rx_cpu_util. : 2.2% / 889.69 Kpps                         total_pps    : 923.66 Kpps                    
async_util.  : 0% / 8.37 bps                              drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 2,032,818 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |      TRANSMITTING |              IDLE |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |            34.28% |              0.0% |                   
--         |                   |                   |                   
Tx bps L2  |        11.01 Gbps |             0 bps |        11.01 Gbps 
Tx bps L1  |        11.16 Gbps |             0 bps |        11.16 Gbps 
Tx pps     |       923.66 Kpps |             0 pps |       923.66 Kpps 
Line Util. |            5.58 % |               0 % |                   
---        |                   |                   |                   
Rx bps     |          0.01 bps |        10.29 Gbps |        10.29 Gbps 
Rx pps     |             0 pps |        889.7 Kpps |        889.7 Kpps 
----       |                   |                   |                   
opackets   |           5974768 |                 0 |           5974768 
ipackets   |                 0 |           5753905 |           5753905 
obytes     |        8902404320 |                 0 |        8902404320 
ibytes     |                 0 |        8320146630 |        8320146630 
tx-pkts    |        5.97 Mpkts |            0 pkts |        5.97 Mpkts 
rx-pkts    |            0 pkts |        5.75 Mpkts |        5.75 Mpkts 
tx-bytes   |            8.9 GB |               0 B |            8.9 GB 
rx-bytes   |               0 B |           8.32 GB |           8.32 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  \

Press 'ESC' for navigation panel...
status: 

tui>
```

**DownLink measurement**
```
start -f stl/udp_1pkt_simple.py -p 1 -m 1000kpps -d 60
```
```
Global Statistics

connection   : localhost, Port 4501                       total_tx_L2  : 10.46 Gbps                     
version      : STL @ v3.08                                total_tx_L1  : 10.61 Gbps                     
cpu_util.    : 37.58% @ 1 cores (1 per dual port)         total_rx     : 10.21 Gbps                     
rx_cpu_util. : 2.42% / 856.69 Kpps                        total_pps    : 904.51 Kpps                    
async_util.  : 0% / 19.76 bps                             drop_rate    : 0 bps                          
total_cps.   : 0 cps                                      queue_full   : 3,331,302 pkts                 

Port Statistics

   port    |         0         |         1         |       total       
-----------+-------------------+-------------------+------------------
owner      |              root |              root |                   
link       |                UP |                UP |                   
state      |              IDLE |      TRANSMITTING |                   
speed      |          200 Gb/s |          200 Gb/s |                   
CPU util.  |              0.0% |            37.58% |                   
--         |                   |                   |                   
Tx bps L2  |             0 bps |        10.46 Gbps |        10.46 Gbps 
Tx bps L1  |             0 bps |        10.61 Gbps |        10.61 Gbps 
Tx pps     |             0 pps |       904.51 Kpps |       904.51 Kpps 
Line Util. |               0 % |             5.3 % |                   
---        |                   |                   |                   
Rx bps     |        10.21 Gbps |             0 bps |        10.21 Gbps 
Rx pps     |       856.69 Kpps |             0 pps |       856.69 Kpps 
----       |                   |                   |                   
opackets   |                 0 |           8875812 |           8875812 
ipackets   |           8526598 |                 0 |           8526598 
obytes     |                 0 |       12834424152 |       12834424152 
ibytes     |       12704631020 |                 0 |       12704631020 
tx-pkts    |            0 pkts |        8.88 Mpkts |        8.88 Mpkts 
rx-pkts    |        8.53 Mpkts |            0 pkts |        8.53 Mpkts 
tx-bytes   |               0 B |          12.83 GB |          12.83 GB 
rx-bytes   |           12.7 GB |               0 B |           12.7 GB 
-----      |                   |                   |                   
oerrors    |                 0 |                 0 |                 0 
ierrors    |                 0 |                 0 |                 0 

status:  -

Press 'ESC' for navigation panel...
status: 

tui>
```

</details>

<a id="latency_measurement"></a>

### Latency measurement

| # | UPF / Date | UpLink<br>Avg<br>(msec) | <br>Max<br>(msec) | <br>Min<br>(msec) | DownLink<br>Avg<br>(msec) | <br>Max<br>(msec) | <br>Min<br>(msec) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| a-1 | Open5GS UPF v2.8.0 (TUN)<br>2026.12.27 | 0.214 | 0.228 | 0.187 | 0.219 | 0.228 | 0.195 |
| a-2 | Open5GS UPF v2.8.0 (TAP)<br>2026.12.27 | 0.233 | 0.245 | 0.210 | 0.246 | 0.261 | 0.223 |
| b | free5GC UPF v1.4.0<br>2026.12.24 | 0.147 | 0.158 | 0.139 | 0.168 | 0.186 | 0.143 |
| c | UPG-VPP v1.13.0<br>2024.03.25 | 0.146 | 0.157 | 0.118 | 0.124 | 0.133 | 0.108 |
| d | eUPF v0.7.2 (native mode)<br>2026.11.30 | 0.154 | 0.171 | 0.127 | 0.155 | 0.172 | 0.134 |
| e-1 | OAI-CN5G-UPF v2.2.1<br>(Simple Switch)<br>2026.12.21 | 0.203 | 0.218 | 0.189 | 0.212 | 0.244 | 0.179 |
| e-2 | OAI-CN5G-UPF v2.2.1<br>(eBPF/XDP)<br>2026.12.21 | 0.172 | 0.193 | 0.139 | 0.168 | 0.181 | 0.147 |

<details><summary>a-1. logs for Open5GS UPF v2.8.0 (TUN)</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            228 
Min latency  |            187 
Avg latency  |            214 
-- Window -- |                
Last max     |            228 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             19 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             10 
RX pkts      |             10 
Max latency  |            228 
Min latency  |            195 
Avg latency  |            219 
-- Window -- |                
Last max     |            228 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             21 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>a-2. logs for Open5GS UPF v2.8.0 (TAP)</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            245 
Min latency  |            210 
Avg latency  |            233 
-- Window -- |                
Last max     |            239 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             17 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            261 
Min latency  |            223 
Avg latency  |            246 
-- Window -- |                
Last max     |            244 
Last-1       |              0 
Last-2       |              0 
Last-3       |              0 
Last-4       |              0 
Last-5       |              0 
Last-6       |              0 
Last-7       |              0 
Last-8       |              0 
Last-9       |              0 
Last-10      |              0 
Last-11      |              0 
Last-12      |              0 
Last-13      |              0 
---          |                
Jitter       |             13 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>b. logs for free5GC UPF v1.4.0</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            158 
Min latency  |            139 
Avg latency  |            147 
-- Window -- |                
Last max     |            139 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             13 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            186 
Min latency  |            143 
Avg latency  |            168 
-- Window -- |                
Last max     |            165 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             17 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>c. logs for UPG-VPP v1.13.0</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            157 
Min latency  |            118 
Avg latency  |            146 
-- Window -- |                
Last max     |            149 
Last-1       |              0 
Last-2       |              0 
Last-3       |              0 
Last-4       |              0 
Last-5       |              0 
Last-6       |              0 
Last-7       |              0 
Last-8       |              0 
Last-9       |              0 
Last-10      |              0 
Last-11      |              0 
Last-12      |              0 
Last-13      |              0 
---          |                
Jitter       |             13 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            133 
Min latency  |            108 
Avg latency  |            124 
-- Window -- |                
Last max     |            130 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |              9 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>d. logs for eUPF v0.7.2 (native mode)</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             10 
RX pkts      |             10 
Max latency  |            171 
Min latency  |            127 
Avg latency  |            154 
-- Window -- |                
Last max     |            145 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             11 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            172 
Min latency  |            134 
Avg latency  |            155 
-- Window -- |                
Last max     |            155 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             12 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>e-1. logs for OAI-CN5G-UPF v2.2.1 (Simple Switch)</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            218 
Min latency  |            189 
Avg latency  |            203 
-- Window -- |                
Last max     |            203 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             14 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            244 
Min latency  |            179 
Avg latency  |            212 
-- Window -- |                
Last max     |            203 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             24 
----         |                
Errors       |              0 

trex>
```

</details>

<details><summary>e-2. logs for OAI-CN5G-UPF v2.2.1 (eBPF/XDP)</summary>

**UpLink measurement**
```
start -f stl/gtp_latency_1pkt_simple.py -p 0 -d 10
```
```
Latency Statistics

   PG ID     |       0        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            193 
Min latency  |            139 
Avg latency  |            172 
-- Window -- |                
Last max     |            174 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             11 
----         |                
Errors       |              0 

trex>
```

**DownLink measurement**
```
start -f stl/udp_latency_1pkt_simple.py -p 1 -d 10
```
```
Latency Statistics

   PG ID     |       1        
-------------+---------------
TX pkts      |             11 
RX pkts      |             11 
Max latency  |            181 
Min latency  |            147 
Avg latency  |            168 
-- Window -- |                
Last max     |            173 
Last-1       |                
Last-2       |                
Last-3       |                
Last-4       |                
Last-5       |                
Last-6       |                
Last-7       |                
Last-8       |                
Last-9       |                
Last-10      |                
Last-11      |                
Last-12      |                
Last-13      |                
---          |                
Jitter       |             11 
----         |                
Errors       |              0 

trex>
```

</details>

<a id="summary"></a>

### Summary

These measurement results show that eBPF/XDP-based eUPF and OAI-CN5G-UPF have relatively outstanding performance even on Proxmox VE VM.
Although I was unable to confirm any performance differences between eUPF and OAI-CN5G-UPF through this simple measurement, I speculate that performance differences can be confirmed through other measurement methods and analyses.
In general, the measurement environment, conditions and tools have a significant impact on the measurement results.

If measuring using virtual machines, it would be better to measure on VMs on a hypervisor such as Proxmox VE.
Also, it is good to select VirtIO as the network interface to ensure that the network does not become a bottleneck in the measurement.

It is very simple mesurement and may not be very meaningful when measuring between virtual machines, but it may be a little helpful when comparing the relative performance of UPF. I would appreciate it if you could use this as a reference as a configuration example when measuring with real devices.

<a id="n6_performance"></a>

### Performance of N6 interface only

Please refer to [this](https://github.com/s5uishida/proxmox_ve_tips#virtio_nic) for the raw network performance benchmark results using iPerf3 and Ping between VMs on my Proxmox VE. These measurements were taken on the N6 interface, so this is not traffic over GTP-U.

---

I would like to thank all the excellent developers and contributors who developed these great systems and tools.

<a id="changelog"></a>

## Changelog (summary)

- [2026.12.29] Updated the VM OS for Open5GS UPF, free5GC UPF (go-upf) and eUPF to Ubuntu 26.04, upgraded the versions of all UPFs except UPG-VPP, and re-measured the performance of all UPFs on Proxmox VE 9.3.1.
- [2026.10.10] Upgraded Proxmox VE from 8.4.19 to 9.2.10 and re-measured all UPFs.
- [2026.08.11] Measured OAI-CN5G-UPF again.
- [2026.08.08] Following [Open5GS UPF commit - upf: Attempt multiple reads on userplane socket per poll callback](https://github.com/open5gs/open5gs/commit/06db7255959405f0ce50cb1a664c4f5d62838a80), measured again to investigate changes in performance. As a result, some improvements were observed.
- [2026.03.01] Measured again using UPG-VPP built on Ubuntu 24.04.
- [2026.02.13] Measured OAI-CN5G-UPF(Simple Switch) again.
- [2026.02.11] Added measurement of OAI-CN5G-UPF(Simple Switch).
- [2026.01.23] Measured again using OAI-CN5G-UPF(eBPF/XDP) built on Ubuntu 24.04.
- [2026.01.18] Initial release. This measurement is an update of the following measurement, adding the measurement of OAI-CN5G-UPF(eBPF/XDP).  
  [Simple Measurement of UPF Performance 9](https://github.com/s5uishida/simple_measurement_of_upf_performance_9)
