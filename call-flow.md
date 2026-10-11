# LTE attach call flow

Source: `pcaps/02_attach_then_release.pcap` (successful attach, then an idle release about 33 s later).
Frame numbers below refer to that capture. SCTP SACK entries in the Info column are transport noise and are omitted.
This capture contains no user-plane data.

## Node map

Nodes were identified from the message flow and confirmed against the source and destination addresses.

| Address | Node |
|---|---|
| 127.0.1.1 | eNB |
| 127.0.0.2 | MME |
| 127.0.0.8 | HSS |
| 127.0.0.3 | SGW-C |
| 127.0.0.6 | SGW-U |
| 127.0.0.4 | SMF (PGW-C role) |
| 127.0.0.7 | UPF (PGW-U role) |
| 127.0.0.9 | PCRF |

## Message sequence

| Step | Frames | Hop (interface) | Message | Purpose |
|---|---|---|---|---|
| S1 Setup | 256-258 | eNB <-> MME (S1-MME) | S1 Setup Request / Response | eNB registers with the MME; PLMN and TAC are checked |
| Attach | 486 | eNB -> MME | Initial UE Message with NAS Attach Request and PDN Connectivity Request | UE asks to attach and to set up a default bearer |
| Identity | 487-488 | MME <-> UE (NAS) | Identity Request / Response | MME does not know the UE, so it asks for the IMSI |
| Auth vector | 489, 501 | MME <-> HSS (S6a) | Authentication-Information Request / Answer | MME fetches the authentication vector |
| Authentication | 502-503 | MME <-> UE (NAS) | Authentication Request / Response | UE verifies the network; MME verifies the UE's response |
| Security | 504, 512 | MME <-> UE (NAS) | Security Mode Command / Complete | NAS integrity protection and ciphering start |
| Subscriber profile | 513, 521 | MME <-> HSS (S6a) | Update-Location Request / Answer | MME obtains the subscription (APN, QoS) |
| ESM info | 522-523 | MME <-> UE (NAS) | ESM Information Request / Response | MME asks for the APN |
| Session request | 525 | MME -> SGW-C (S11) | Create Session Request | MME asks for a default bearer session |
| SGW user plane | 526-527 | SGW-C <-> SGW-U (Sxa, PFCP) | Session Establishment | SGW-C programs SGW-U |
| PGW request | 528 | SGW-C -> SMF (S5/S8-C) | Create Session Request | Request passed to the PGW side |
| Policy | 529, 535 | SMF <-> PCRF (Gx) | Credit-Control Request / Answer | SMF obtains policy and QoS |
| PGW user plane | 536-537 | SMF <-> UPF (Sxb, PFCP) | Session Establishment | SMF programs the UPF; the UE address is allocated |
| Session response | 538-541 | SMF -> SGW-C -> MME | Create Session Response (with a PFCP modification at SGW-U) | Result returned to the MME |
| Attach accept | 542 | MME -> eNB (S1-MME) | Initial Context Setup Request with Attach Accept and Activate Default EPS Bearer | Bearer set up; UE receives its IP |
| Attach complete | 548 | eNB -> MME | Initial Context Setup Response with Attach Complete | Attach finished |
| Downlink path | 549-553 | MME <-> SGW-C <-> SGW-U | Modify Bearer Request / Response | Downlink path to the eNB established |
| Release | 1035-1041 | eNB, MME, SGW-C, SGW-U | UE Context Release (cause: user-inactivity) | Idle UE released |

The attach runs from frame 486 (30.58 s) to frame 548 (30.99 s), about 0.4 s.

## Key values in the capture

| Field | Value | Where |
|---|---|---|
| IMSI | 001010123456780 | Identity Response, frame 488 |
| PLMN | 00f110 on the wire, which is MCC 001 / MNC 01 (BCD, nibble-swapped, filler digit f) | S1AP |
| TAC | 1 | S1AP and the TAI list in Attach Accept |
| Attach type / result | EPS attach / EPS only | Frames 486, 542 |
| APN | internet | Frame 542 |
| Default bearer QCI | 9 | Frame 542 |
| APN-AMBR | 768 Mbps downlink and uplink (total) | Frame 542 |
| UE IP address (PDN IPv4) | 10.45.0.2 | Frame 542 |
| S1-U endpoint | 127.0.0.6 (SGW-U) | Initial Context Setup Request |

## Failures seen at these steps

| Step | Failure | Details |
|---|---|---|
| S1 Setup | TAC mismatch between eNB and MME | See Scenario A in failure-scenarios.md |
| Auth vector (S6a) | Subscriber unknown to the HSS | See Scenario B in failure-scenarios.md |
