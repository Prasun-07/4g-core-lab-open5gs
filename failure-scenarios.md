# Failure scenarios

Each entry gives the change or cause, what was observed, where it first appeared, the root cause and the fix.
Baseline for comparison: `pcaps/02_attach_then_release.pcap` (successful attach).

## Scenario A: TAC mismatch between eNB and MME

**Cause:** The eNB advertised TAC 0x0007 while the MME serves TAC 1.

**Symptom (eNB):** `S1 Setup Failure. Cause: misc - unknown-PLMN`, followed by repeated S1 connection retries.

**First place it appears:** MME log, `S1-Setup failure: Cannot find Served TAI. Check 'mme.tai' configuration`,
then `eNB-S1[127.0.1.1] connection refused`. The PLMN itself was correct, so the "unknown-PLMN" cause text
in S1AP is misleading: the mismatch was in the tracking area.

**Root cause:** `rr.conf` held the TAC. Under `sudo`, the eNB read the default `rr.conf` from root's home
(TAC 0x0007) instead of the edited one in the user's home.

**Fix:** Use absolute paths for `sib.conf`, `rr.conf` and `rb.conf` in `enb.conf`, and set `tac = 0x0001;` in `rr.conf`
to match `tac: 1` in `mme.yaml`.

**Takeaway:** The flow fails at the first interface (S1-MME), before any UE is involved, so check eNB and MME
tracking area and PLMN configuration first.

## Scenario B: Unknown subscriber (IMSI not provisioned in HSS)

**Change made:** UE IMSI set to 001010123456781 (the HSS holds only 001010123456780).

**Symptom (UE):** Attach is rejected. srsUE prints `Received Attach Reject. Cause= 08`.

**First place it appears:** HSS log, `Cannot find IMSI in DB`, at the same moment the S6a
Authentication-Information Answer returns DIAMETER_ERROR_USER_UNKNOWN (5001) (capture frames 764 and 770).

**Message sequence:** S1 Setup, Attach Request, Identity Request/Response, S6a Authentication-Information
Request, S6a Answer (5001), NAS Attach Reject (EMM cause 8, frame 771), UE Context Release. No Authentication,
Security Mode, Update-Location or Create Session messages occur. The failure takes about 5 ms in the MME log.

**Root cause:** The HSS has no subscriber record for this IMSI, so it cannot generate an authentication vector.

**Fix:** Correct the IMSI in the UE, or provision the subscriber in the Open5GS WebUI.

**Takeaway:** The flow stops at the S6a interface, so the HSS or its subscriber database is the first place to
check. The MME log shows the result code and the HSS log states the cause directly.

**Evidence:** `pcaps/04_unknown_subscriber.pcap`

## Observed failure: attach succeeds but there is no data path (missing UE network namespace)

**Symptom (UE):** `Network attach successful. IP: 10.45.0.2`, immediately followed by
`Failed to setup/configure GW interface`, then an RRC Connection Release. No traffic can be sent from the UE.

**Where it shows:** The UE console. The core signalling in the capture is a complete, healthy attach, so
the problem is on the UE side. About 33 s after the attach the eNB releases the idle UE
(`UEContextReleaseRequest`, cause user-inactivity, frame 1035).

**Root cause:** The `ue1` network namespace configured in `ue.conf` did not exist. Namespaces are lost when
WSL restarts.

**Fix:** Create the namespace before starting srsUE (`sudo ip netns add ue1`, included in `scripts/lab-up.sh`),
then add the default route inside it.

**Takeaway:** A clean attach in the capture with no user-plane traffic points away from the core and toward the UE's
local network setup.

**Evidence:** `pcaps/02_attach_then_release.pcap`

## Observation: wrong UE key has no effect while a NAS security context exists

**Change made:** The UE key K was changed by one character (last hex digit f to 0).

**Observed:** The attach still succeeded (`Network attach successful`, IP 10.45.0.3). The capture (frames 339 to 374)
contains no Identity, S6a Authentication-Information, NAS Authentication or Security Mode messages: the flow goes
from the Attach Request straight to the ESM information exchange, the Gx request and the Attach Accept. The MME
log shows the Initial UE Message already carried the UE's S-TMSI with its IMSI, so the MME recognised the UE
from the previous attach.

**Interpretation:** This is consistent with the MME and UE reusing the NAS security context from the earlier
attach, so authentication was skipped and the key was never used. The key only matters when the MME starts a
fresh authentication.

**Takeaway:** A "successful" attach does not prove the credentials are correct. Check whether authentication
actually ran in the capture.

**Evidence:** `pcaps/05a_wrong_key_context_reuse.pcap`
