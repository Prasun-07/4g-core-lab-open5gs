# Failure scenarios

Each entry: the change made, what was observed, where it first appeared, the root cause and the fix.
Baseline for comparison: pcaps/02_attach_then_release.pcap (successful attach).

## Scenario B: Unknown subscriber (IMSI not provisioned in HSS)

**Change made:** UE IMSI set to 001010123456781 (the HSS holds only 001010123456780).

**Symptom (UE):** Attach is rejected. srsUE prints "Received Attach Reject. Cause= 08".

**First place it appears:** HSS log, "Cannot find IMSI in DB", at the same moment the S6a
Authentication-Information Answer returns DIAMETER_ERROR_USER_UNKNOWN (5001)
(capture frames 764 and 770).

**Message sequence:** S1 Setup, Attach Request, Identity Request/Response, S6a Authentication-Information
Request, S6a Answer (5001), NAS Attach Reject (EMM cause 8, frame 771), UE Context Release.
No Authentication, Security Mode, Update-Location or Create Session messages occur.

**Root cause:** The HSS has no subscriber record for this IMSI, so it cannot generate an authentication vector.

**Fix:** Correct the IMSI in the UE, or provision the subscriber in the Open5GS WebUI.

**Troubleshooting takeaway:** The flow stops at the S6a interface, so the HSS or its subscriber database is
the first place to check. The MME log shows the result code, and the HSS log states the cause directly.

**Evidence:** pcaps/04_unknown_subscriber.pcap
