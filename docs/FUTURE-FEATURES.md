# NetOps Range — Future Features

A living parking lot for ideas that are out of POC scope but should shape architectural decisions today so they remain cheap to add later.

> **Rule:** Nothing in this file is being built now. Items move out of this doc and into a real spec under `docs/superpowers/specs/` when they're picked up.

---

## 1. Drag-and-drop topology builder

Let users build a network from scratch on an empty canvas: drag routers, switches, firewalls, servers, and end-user nodes out of a palette; draw links between specific interfaces; configure each device. Step-by-step instructions walk a true beginner through it node by node.

**Why it matters:** Stronger pedagogy for users learning network *design*, not just operations. Pre-built templates remain available for users who want to skip straight to troubleshooting.

**Architectural hooks already in POC:**
- React Flow canvas component is already the topology renderer — adding edit/draw mode is additive.
- Containerlab topologies are declarative YAML — the builder generates the same YAML the pre-built templates use. No new orchestration path.

---

## 2. Cohort / multiplayer mode with AI program manager

A shared lab instance hosts 4-5 junior network engineers simultaneously. Organic faults fire across the network. An AI program manager (Claude API) watches network state, generates tickets, assigns them to idle engineers, evaluates resolutions, escalates when needed. One human user can also take the program manager role instead of the AI.

**Why it matters:** Maps directly to how real network ops teams work. Teaches collaboration, ticket hygiene, communication — skills solo training can't deliver. The AI program manager is a perfect Claude API use case.

**Architectural hooks already in POC:**
- Lab instances are first-class, separate from users. M:N user↔lab relationship in the schema from day one.
- `tickets` table exists in the schema from day one (POC just doesn't render any).
- Roles exist in the schema (`engineer`, `program_manager`, `observer`) — POC only uses `engineer`.
- Real-time state goes over WebSockets, not polling — broadcast to a "lab room" later is a feature, not a refactor.

---

## 3. Senior network engineer track

Higher-difficulty content for users who already know the fundamentals. Larger topologies, multi-site BGP, DMVPN, carrier-grade scenarios, ambiguous incident scenarios where root cause is non-obvious.

**Why it matters:** Gives the platform a long career arc — users grow with it instead of outgrowing it.

**Architectural hooks already in POC:**
- Lab content is data, not code. Adding a new lab is a YAML topology + a validation spec + an instructions file. No engine changes needed.
- Difficulty/track is a field on the lab metadata.

---

## 4. Cisco IOS / IOS-XE / NX-OS device support

Add Cisco containerized images (cEOS, c8000v, etc.) alongside VyOS and FRR.

**Why it matters:** Cisco is the dominant enterprise vendor; users will expect it.

**Architectural hooks already in POC:**
- Device driver abstraction layer (`VyOSDriver`, `FRRDriver`, future `CiscoIOSDriver`) is built from day one. Adding Cisco is a new driver class implementing the same interface, not an architectural change.
- Containerlab natively supports Cisco containerized images.

---

## 5. Literal animated packet flow on links ("data center sim" wow layer)

Sparkly glowing dots travel along the cables in real time, sampled from real packet captures. Pure visual flourish on top of the NOC telemetry that drives actual decisions.

**Why it matters:** Wow factor. Gamified feel. Sells the product in a screenshot.

**Architectural hooks already in POC:**
- React Flow edges are custom components — adding an animated overlay layer is additive.
- Containerlab supports per-link packet capture natively.
- If React Flow's animation budget gets squeezed, we drop down to Pixi.js for the traffic layer specifically without touching the rest.

---

## 6. Authentication and multi-user isolation

Real auth (Clerk or Auth0), per-user lab instance isolation via Linux network namespaces, fair scheduling, quotas.

**Why it matters:** Required before any real users touch the platform.

**Architectural hooks already in POC:**
- All API endpoints take a `user_id` (hardcoded to a single user during POC).
- Database schema has `users` and `user_id` foreign keys everywhere from day one.
- Lab orchestration layer separates "who owns this instance" from "what the instance does."

---

## 7. Networking domain expansion — security, SDN, automation, cloud

Beyond traditional routing/switching labs, expand into adjacent networking domains. Each becomes its own track with its own labs, validation rules, and fault scenarios.

### 7a. Network security

Firewall configuration (VyOS firewall, eventual Palo Alto / Fortinet containerized images), ACL design, site-to-site and remote-access VPN, IDS/IPS scenarios (Suricata/Snort containers), zero-trust segmentation labs.

**Feasibility:** High. New labs + a few new driver methods (`get_firewall_rules`, `apply_acl`). Containerlab already supports Palo Alto and Fortinet container images. The driver abstraction handles vendor differences.

### 7b. Software-defined networking (SDN)

OpenFlow labs with Open vSwitch as the data plane and ONOS or OpenDaylight as the controller. P4 runtime labs for users learning programmable data planes. Intent-based networking exercises.

**Feasibility:** Medium. SDN is a different paradigm (controller + data plane) so it gets its own lab category and likely its own UI panel for "controller view." Containerlab supports OvS and ONOS natively. The device driver abstraction extends cleanly — an `OpenFlowSwitchDriver` is just another implementation.

### 7c. Network automation

Teach Ansible, Nornir, NAPALM, and raw Python automation against the lab topology. The user writes a playbook or script that configures multiple devices, and the validation engine checks the resulting network state — same engine as everything else.

**Feasibility:** Very high. **This is the most natural extension we have.** The platform already speaks to devices via Python drivers; teaching automation is literally "the user writes the kind of code we already wrote." We add a code editor panel (Monaco) and a sandboxed Python execution environment per lab. The validation engine doesn't change at all.

### 7d. Cloud networking

AWS VPCs, Transit Gateway, Direct Connect, Azure VNets/ExpressRoute, GCP VPCs/Cloud Interconnect, hybrid cloud connectivity scenarios.

**Feasibility:** Medium-high, but **architecturally distinct** from everything else. There's no simulator — the user is configuring real (or mocked) cloud APIs. Two viable paths:
- **LocalStack** for AWS (free, runs as a container, mocks most VPC primitives well enough for training). Probably the right starting point.
- **Real cloud sandbox accounts** with strict quotas and auto-teardown. More authentic but introduces credential management and real cost exposure.

This domain gets its own orchestration path (a `CloudOrchestrator` parallel to `LabOrchestrator`) but reuses the validation engine pattern (declarative expected state → check actual state via cloud SDKs instead of SSH).

**Architectural hooks already in POC:**
- The validation engine's rule format is data-driven, not Containerlab-specific. A future cloud rule like `{type: "vpc_peering", source: "vpc-a", target: "vpc-b", expected: "active"}` works in the same engine.
- `LabOrchestrator` is one class among potential others; `CloudOrchestrator` slots in beside it.

---

## 8. Change management / documentation tasks

Beyond break/fix: tasks like "add a VLAN for the new department," "swap this switch for a higher-capacity model," "write a runbook explaining the OSPF redistribution choice." Validation extends to checking documentation quality (likely via Claude API).

**Why it matters:** Real network engineers spend more time on change management and docs than on emergencies. Training has to reflect that.

**Architectural hooks already in POC:**
- Validation engine is driver-abstracted and rule-based — adding "check that file X exists and contains Y" is a new rule type, not an engine rewrite.
