# sdcore-pcf — IMS-enabled

A fork of [omec-project/pcf](https://github.com/omec-project/pcf) at tag **v3.0.0**, carrying the
changes that let SD-Core authorize IMS media and drive the SMF to install a dedicated GBR bearer.

Branch `setu-ims-rel1` is the SETU IMS Release 1 line. The first commit on it is the unmodified
upstream tree, so `git diff <baseline>..HEAD` shows exactly what we changed and nothing else.

## Why

The PCF is where an IMS call becomes network policy. An `Npcf_PolicyAuthorization` app-session arrives
describing the media a call needs; the PCF has to find the PDU session it belongs to, decide that the
media is GBR, and hand the SMF a decision it will accept. Stock v3.0.0 does none of those three
reliably, because none of them was exercised by a non-IMS deployment.

## What changed

7 files modified, 1 added — 19 hunks, +158 / −10.

| Area | Files |
|---|---|
| Session binding | `context/ue.go` · `context/context.go` |
| GBR classification and app-session lifecycle | `producer/policyauthorization.go` |
| PCC rules and ARP serialisation | `util/pcc_rule.go` · `producer/smpolicy.go` |
| N7 notification and policy polling | `internal/notifyevent/send_smpolicy_update.go` · `polling/pcc_policy_config.go` |
| SBI transport | `insecure_tls.go` *(new)* |

`go.mod` and `go.sum` are **byte-identical to upstream v3.0.0**, with zero `replace` directives.

## The changes in detail

**Finding the right PDU session.** The UE's IPv4 address is the only reliable join key between an Rx
app-session and a PDU session — the terminating leg of a call carries no GPSI. Stock code returned the
first policy in the map regardless of address, which bound a callee's IP to whichever UE happened to
be first and poisoned the IP-to-SUPI association for every later call. Matching is now exact, and the
fallback scan stops at the first UE that actually binds instead of being overwritten by a later empty
one.

**Treating IMS media as GBR.** When the media-type mapping falls through to its default, IMS voice is
now classified as 5QI 1 (conversational voice). Without this the flow is authorized non-GBR, the
handset cannot complete its QoS precondition, and the call fails at `580 Precondition Failure`.

**Withdrawing a rule at call end.** Removing a media component used a key built from JSON map-key
strings, which did not match the composite `MedCompN-FNum` key used when the rule was created. The
removal silently did nothing, so voice PCC rules accumulated across calls until a PDU modification
grew too large and calls began failing. The key now matches on both sides.

**Not accumulating orphaned app-sessions.** An abnormal call end — a lost BYE, a crashed gNB, no STR —
leaves an app-session whose GBR rules are never released. A new app-session for the same subscriber
means any prior call is over, so stale sessions for that subscriber are purged at that point,
making accumulation structurally impossible rather than a thing to be restarted out of.

**Serialising something the SMF will accept.** ARP `PreemptCap` and `PreemptVuln` are non-pointer,
non-omitempty enums in `openapi/v2`. Left unset they marshal as `""`, which the SMF's strict decoder
rejects as an invalid `PreemptionCapability`, returning 400 on the policy callback. They are now set
at every construction site. Notably the fix is on the producer side rather than by forking the shared
model.

## Building

```bash
make docker-build
```

Standard upstream tooling against the pinned `go.mod`.

## Verified

Media authorization and release for VoNR and video calls, end to end on commercial handsets against a
Kamailio IMS bridged by [SETU](https://github.com/coranlabs/SETU). The runtime `PCFDBG-*` markers in
this branch are what we used to prove the deployed binary matched this source.

## Licence

Apache-2.0, as upstream. See `LICENSE` and `NOTICE`.
