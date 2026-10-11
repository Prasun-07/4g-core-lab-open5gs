# 4G LTE Core Network Lab (Open5GS + srsRAN 4G)

A working 4G network on a single laptop, used to study LTE attach signalling and to practise troubleshooting
core-network failures from logs and packet captures.

The lab runs a full EPC core (Open5GS) with a simulated base station and phone (srsRAN 4G, ZMQ virtual radio).
A UE attaches, authenticates, receives an IP address from the core and passes traffic through it.

> All credentials in this repo (IMSI, K, OPc) are public test values from the Open5GS and srsRAN guides.
> They are for lab use only.

## Architecture

```
UE (srsue) ~~ZMQ virtual radio~~ eNB (srsenb) --S1-MME (S1AP/SCTP)--> MME --S6a (Diameter)--> HSS
                                    |                                  |
                                    |                                  +--S11 (GTPv2-C)--> SGW-C --S5/S8-C--> SMF (PGW-C) --Gx--> PCRF
                                    |                                                       |                      |
                                    +--S1-U (GTP-U)--> SGW-U <--Sxa (PFCP)-- SGW-C          +--Sxb (PFCP)--> UPF (PGW-U) --> internet
```

| Node | Role | Loopback address in this lab |
|---|---|---|
| eNB | Base station (srsRAN) | 127.0.1.1 |
| MME | Signalling and mobility | 127.0.0.2 |
| HSS | Subscriber database and keys | 127.0.0.8 |
| SGW-C / SGW-U | Serving gateway, control and user plane | 127.0.0.3 / 127.0.0.6 |
| SMF / UPF | PDN gateway roles (PGW-C / PGW-U) | 127.0.0.4 / 127.0.0.7 |
| PCRF | Policy and QoS | 127.0.0.9 |

## Results

- The UE completes the full LTE attach and receives IP 10.45.0.2 from the core.
- Traffic from the UE reaches the core gateway (10.45.0.1) and the internet through the core, with 0% packet loss.
- The attach signalling was captured and mapped message by message across S1-MME, S6a, S11, S5/S8, Gx and PFCP:
  see [call-flow.md](call-flow.md).
- Three failures were reproduced or debugged and documented with root cause and fix:
  see [failure-scenarios.md](failure-scenarios.md).

## Repository contents

| Path | Contents |
|---|---|
| [setup.md](setup.md) | Install and run steps with exact versions and the problems hit along the way |
| [call-flow.md](call-flow.md) | Annotated attach call flow with capture frame numbers and node addresses |
| [failure-scenarios.md](failure-scenarios.md) | Failures observed: change, symptom, first place it appears, root cause, fix |
| `configs/` | The edited MME, eNB, RR and UE configuration files |
| `pcaps/` | Small filtered captures (the radio sample stream is excluded) |
| `scripts/lab-up.sh` | Restores the settings that reset when WSL restarts |

## Tools and versions

WSL2 (Ubuntu 22.04), Open5GS v2.8.0, srsRAN 4G 25.10.0 (ZMQ), MongoDB 8.0, tcpdump, Wireshark/tshark 3.6.

## What I learned

- The interface where messages stop identifies the node to check. A missing subscriber stops the flow at S6a
  (the HSS), and a TAC mismatch stops it at S1 Setup (the MME).
- Error text can point at the wrong layer. A TAC mismatch was reported by the eNB as "unknown-PLMN".
- Reading the MME and HSS logs together with the capture gives the fastest diagnosis.

## Limitations

The radio is simulated with ZMQ, there is a single UE, and all nodes run on loopback addresses, so there is no
real radio or network latency. Roaming, handover, charging and 2G/3G core nodes are not covered.
