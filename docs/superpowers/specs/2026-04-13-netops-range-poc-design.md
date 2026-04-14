# NetOps Range — POC Design Spec

**Date:** 2026-04-13
**Status:** Draft, pending user approval
**Scope:** Proof of concept only. Future features tracked in [docs/FUTURE-FEATURES.md](../../FUTURE-FEATURES.md).

---

## 1. Product Overview

NetOps Range is a network engineer training platform. Users open a structured enterprise network lab, configure the topology to spec, submit it for automated validation, and then enter a training phase where organic faults are injected and they must diagnose and resolve real network problems through a NOC-style dashboard.

The product has three modes on the long-term roadmap:
- **Build mode** — drag-and-drop topology creation (future)
- **Configure mode** — pre-built topology, user configures it (POC scope)
- **Operate mode** — monitor live network, respond to faults and tickets (POC scope, single fault)

The POC ships **one lab** (Secure Healthcare Infrastructure), **one fixed topology**, **one fault scenario**, and the full end-to-end loop: spawn → configure → validate → fault → diagnose → resolve.

---

## 2. POC Scope

### In scope

- One lab: Secure Healthcare Infrastructure Environment
- Topology: 2 VyOS routers (`r1`, `r2`), 1 multilayer switch (`sw1`), 2 end-host PCs (`pc1`, `pc2`)
- Step-by-step instructions panel
- In-browser device terminal (xterm.js, SSH proxied over WebSocket)
- Topology canvas with custom-styled nodes (React Flow + Framer Motion)
- Validation engine: SSH into devices, verify interfaces, OSPF adjacency, VLANs, end-to-end ping
- Fault injection engine: one scenario (shut down R1↔R2 core link)
- NOC dashboard panel: link state, interface state, active alerts, ticket queue
- Single-user, no auth (hardcoded `user_id` at the API layer)
- Local dev via `docker-compose up`
- Deployed staging on a single AWS EC2 `t4g.small`, ~$15/month
- CI/CD: GitHub Actions (lint, test, coverage gate, build, auto-deploy on merge to `dev`, manual-approval deploy on merge to `main`)

### Explicitly out of scope (deferred to future features)

- Drag-and-drop topology builder
- Multi-user / cohort / AI program manager
- Authentication and per-user lab isolation
- Cisco device support
- More than one lab
- More than one fault scenario
- Literal animated packet flow on links (NOC telemetry only in POC; gamified packet animation is a polish layer added later)
- Change management tasks (add a VLAN, swap a switch, write a runbook)
- Network security, SDN, network automation, cloud networking domains
- RDS (Postgres runs in Docker on the same EC2 host for the POC)
- Redis (deferred until WebSocket scaling demands it)

### Architectural hooks reserved for future features

These are present in the POC's data model and code structure but unused:
- `users` table with foreign keys throughout — POC hardcodes one user
- `tickets` table — POC writes one ticket when the fault fires; UI doesn't render a queue yet
- `roles` enum (`engineer`, `program_manager`, `observer`) — POC only uses `engineer`
- M:N user↔lab_instance relationship — POC always 1:1
- Device driver abstraction layer — required from day one to keep Cisco a one-driver addition
- Validation rules are declarative YAML data, not Python code, so new labs add no engine code
- Fault scenarios are declarative YAML data, same reason
- Containerlab is wrapped in a `LabOrchestrator` class so a future swap of simulator is one file
- WebSocket-first communication so cohort "lab room" broadcasting is additive later

---

## 3. System Architecture

The platform is four logical services. In the POC they all run as containers on a single EC2 host via `docker-compose`. The architecture supports lifting any one service to its own host later by changing connection strings, with no code changes.

```
┌──────────────────────────────────────────────────────────────┐
│                          Browser                              │
│  React + Vite + TypeScript + React Flow + Framer Motion       │
│  - Topology canvas (custom nodes, link animations)            │
│  - NOC dashboard (telemetry, alerts, ticket queue)            │
│  - Device terminal panel (xterm.js, opens on node click)      │
│  - Lab instructions panel + Submit button                     │
└──────────────────┬────────────────────────┬───────────────────┘
                   │ HTTPS REST              │ WebSocket
                   │                         │ (real-time state)
┌──────────────────▼─────────────────────────▼──────────────────┐
│                      API Gateway                              │
│              FastAPI + Uvicorn + Pydantic                     │
│  - REST: labs, instances, validation runs, tickets            │
│  - WebSocket: telemetry stream, fault events, terminal proxy  │
│  - Hardcoded single user_id in POC; auth-ready schema         │
└────────┬────────────────┬───────────────┬─────────────────────┘
         │                │               │
         ▼                ▼               ▼
┌──────────────┐ ┌────────────────┐ ┌──────────────────────┐
│ Lab          │ │ Validation     │ │ Fault Injection      │
│ Orchestrator │ │ Engine         │ │ Engine               │
│              │ │                │ │                      │
│ Wraps        │ │ Driver-        │ │ Driver-abstracted.   │
│ Containerlab │ │ abstracted.    │ │ Schedules faults     │
│ CLI. Spawns  │ │ SSHes via      │ │ from a YAML scenario │
│ topology     │ │ Netmiko/NAPALM │ │ file. Emits events.  │
│ from YAML.   │ │ per device.    │ │                      │
└──────┬───────┘ └────────┬───────┘ └──────────┬───────────┘
       │                  │                    │
       └──────────────────┼────────────────────┘
                          ▼
              ┌─────────────────────────┐
              │   Containerlab + Docker │
              │   VyOS / FRR containers │
              │   Linux netns isolation │
              └─────────────────────────┘

        ┌──────────────────────────────┐
        │  Postgres (in Docker on POC) │
        │  labs, instances, runs,      │
        │  tickets, users, telemetry   │
        └──────────────────────────────┘
```

### Key architectural decisions

1. **Three engines, not one monolith.** Lab orchestration, validation, and fault injection are separate Python modules with clean interfaces. They share the device driver layer but otherwise know nothing about each other. This is what makes adding Cisco a one-driver change instead of a rewrite.

2. **WebSocket-first for live state.** Telemetry, fault events, validation progress, and the in-browser device terminal all flow over WebSockets. Polling is reserved for things that genuinely don't need to be live. Cohort mode later is "broadcast to the lab room" instead of "rip out the polling layer."

3. **Containerlab is wrapped, not depended on directly.** All Containerlab calls go through one `LabOrchestrator` class. Swapping simulators later is one file.

4. **Postgres is the single source of truth.** Lab definitions, instances, validation runs, tickets, telemetry snapshots — all in Postgres. No second database. No Redis.

5. **Single EC2 deployment, multi-service architecture.** All four services run as containers on one `t4g.small` via docker-compose. They communicate via container networking. Lifting one service to its own host later changes connection strings, nothing else.

---

## 4. Device Driver Abstraction Layer

This is the hinge that makes the platform vendor-extensible. **Nothing outside the driver layer ever knows what vendor a device is.**

### The principle

The validation engine doesn't write VyOS commands. The fault injector doesn't write Cisco commands. They speak in *intent* (`shutdown_interface("eth1")`, `get_ospf_neighbors()`) and the driver translates intent into vendor-specific syntax.

If `set interfaces ethernet eth1 disable` (VyOS syntax) appears anywhere outside `vyos_driver.py`, the abstraction has been violated and we fix it before merging.

### The interface

```python
# drivers/base.py

from abc import ABC, abstractmethod
from dataclasses import dataclass

@dataclass
class InterfaceState:
    name: str
    admin_up: bool
    oper_up: bool
    ipv4_address: str | None
    mtu: int

@dataclass
class OSPFNeighbor:
    neighbor_id: str
    state: str          # normalized: "Full", "Init", "Down", etc.
    interface: str

@dataclass
class DeviceFacts:
    hostname: str
    vendor: str
    os_version: str
    model: str | None

class DeviceDriver(ABC):
    """
    Vendor-agnostic interface for talking to a network device.
    Every supported vendor implements this. Nothing else in the
    platform talks to devices directly.
    """

    def __init__(self, host: str, port: int, username: str, password: str): ...

    @abstractmethod
    def connect(self) -> None: ...
    @abstractmethod
    def disconnect(self) -> None: ...

    @abstractmethod
    def get_facts(self) -> DeviceFacts: ...
    @abstractmethod
    def get_interfaces(self) -> list[InterfaceState]: ...
    @abstractmethod
    def get_ospf_neighbors(self) -> list[OSPFNeighbor]: ...
    @abstractmethod
    def get_vlans(self) -> list[int]: ...
    @abstractmethod
    def get_running_config(self) -> str: ...

    @abstractmethod
    def shutdown_interface(self, interface: str) -> None: ...
    @abstractmethod
    def no_shutdown_interface(self, interface: str) -> None: ...
    @abstractmethod
    def apply_config(self, config_lines: list[str]) -> None: ...

    @abstractmethod
    def ping(self, target: str) -> bool: ...
```

### POC implementations

- `VyOSDriver` — wraps Netmiko for SSH; uses NAPALM where its VyOS support is reliable
- `FRRDriver` — wraps Netmiko; FRR has limited NAPALM coverage so most reads parse VTY output

Both are real classes with real tests. The POC lab uses VyOS for the two routers (`r1`, `r2`) and a custom-built Docker image at `images/multilayer-switch/` running **Open vSwitch (L2 switching + VLANs) plus FRR (L3 routing)** for the multilayer switch (`sw1`). The FRR driver exists because that L3 layer on `sw1` is what `FRRDriver` talks to. End-host PCs (`pc1`, `pc2`) are plain Alpine Linux containers and need no driver — they're driven via direct `docker exec` from the orchestrator for ping checks.

### The factory

A single `get_driver(device_record)` function looks at `device_record.vendor` and returns the right driver instance. This is the *only* place vendor-name-to-class mapping exists.

```python
# drivers/factory.py
DRIVER_REGISTRY = {
    "vyos": VyOSDriver,
    "frr":  FRRDriver,
    # "cisco_ios":   CiscoIOSDriver,    # added later, no other changes
}

def get_driver(device: DeviceRecord) -> DeviceDriver:
    cls = DRIVER_REGISTRY[device.vendor]
    return cls(host=device.mgmt_ip, port=device.mgmt_port,
               username=device.username, password=device.password)
```

Adding Cisco later is: write `cisco_ios_driver.py`, add one line to the factory.

### What this layer is not

- **Not a config language.** Drivers expose the operations the validation engine and fault injector actually need. New methods are added when a real consumer needs one — never speculatively.
- **Not a transport abstraction.** Drivers can use SSH, NETCONF, REST, gNMI — whatever the vendor supports best. The abstraction is at the *operation* level, not the *protocol* level.
- **Not a topology builder.** That is Containerlab's job. Drivers only talk to devices that already exist.

---

## 5. Lab Orchestration Layer

A thin Python wrapper around Containerlab's CLI and Docker that knows how to spawn, inspect, and tear down a lab topology.

### Responsibilities

- Read a lab definition from disk
- Spawn the topology via `containerlab deploy -t <topology.yaml>`
- Track the resulting **lab instance** in Postgres
- Expose per-device management endpoints (IP, SSH port) for the driver factory
- Tear down the instance via `containerlab destroy -t <topology.yaml>`

### Lab on-disk format

```
labs/
└── healthcare-secure-infra/
    ├── lab.yaml                 # NetOps Range metadata
    ├── topology.clab.yaml       # Containerlab topology (vendor-pure)
    ├── instructions.md          # Step-by-step user instructions
    ├── validation.yaml          # Declarative validation rules
    └── faults/
        └── core-link-down.yaml  # One fault scenario
```

**`lab.yaml`** — the NetOps Range metadata wrapper:

```yaml
id: healthcare-secure-infra
name: Secure Healthcare Infrastructure Environment
difficulty: junior
estimated_minutes: 60
description: |
  Build a secure healthcare network with redundant routing,
  VLAN segmentation, and OSPF between core routers.
topology_file: topology.clab.yaml
instructions_file: instructions.md
validation_file: validation.yaml
fault_scenarios:
  - faults/core-link-down.yaml
```

**`topology.clab.yaml`** — pure Containerlab, no NetOps Range concepts leaked in:

```yaml
name: healthcare-secure-infra
topology:
  nodes:
    r1:
      kind: vyos
      image: vyos/vyos:1.4
    r2:
      kind: vyos
      image: vyos/vyos:1.4
    sw1:
      kind: linux
      image: netopsrange/multilayer-switch:latest
    pc1:
      kind: linux
      image: netopsrange/endhost:latest
    pc2:
      kind: linux
      image: netopsrange/endhost:latest
  links:
    - endpoints: ["r1:eth1", "r2:eth1"]
    - endpoints: ["r1:eth2", "sw1:eth1"]
    - endpoints: ["r2:eth2", "sw1:eth2"]
    - endpoints: ["sw1:eth3", "pc1:eth1"]
    - endpoints: ["sw1:eth4", "pc2:eth1"]
```

This is exactly the format Containerlab takes natively, which means the future drag-and-drop builder generates this same YAML and anyone who knows Containerlab can write a lab without learning a NetOps Range DSL.

### Orchestrator interface

```python
# orchestrator/lab_orchestrator.py

class LabOrchestrator:
    async def list_labs(self) -> list[LabDefinition]: ...
    async def get_lab(self, lab_id: str) -> LabDefinition: ...

    async def spawn_instance(self, lab_id: str, user_id: str) -> LabInstance: ...
    async def get_instance(self, instance_id: str) -> LabInstance: ...
    async def list_instances(self, user_id: str) -> list[LabInstance]: ...

    async def get_device_endpoints(self, instance_id: str) -> list[DeviceEndpoint]: ...
    # DeviceEndpoint = (device_name, vendor, mgmt_ip, ssh_port, console_url)

    async def destroy_instance(self, instance_id: str) -> None: ...
```

The orchestrator returns `DeviceEndpoint` objects that the validation engine and fault injector use to construct drivers via the factory. The orchestrator knows nothing about drivers, OSPF, tickets, or telemetry. It only knows "this lab has 5 devices, here's how to reach each one, here's the vendor of each one."

### Lab instance lifecycle (POC)

```
created ──► provisioning ──► running ──► validating ──► passed
                                    │              └──► failed
                                    │
                                    └─► faulted ──► resolving ──► resolved
                                                              └──► failed

                                                  ──► destroyed (terminal)
```

For the POC, **one user has at most one running instance at a time**, enforced at the API layer. Multiple parallel instances per user is a multi-user-mode concern.

---

## 6. Validation Engine

**Validation is declarative, not scripted.** Each lab ships a `validation.yaml` listing expected state. The engine reads the file, builds a check plan, runs each check via the device driver layer, and reports pass/fail with specific reasons. No Python per lab. No vendor syntax in the engine.

### POC rule types

```yaml
# labs/healthcare-secure-infra/validation.yaml
checks:
  - id: r1-eth1-up
    type: interface_state
    device: r1
    interface: eth1
    expected:
      admin_up: true
      oper_up: true

  - id: r1-r2-ospf-adjacency
    type: ospf_neighbor
    device: r1
    expected:
      neighbor: r2
      state: Full

  - id: sw1-vlan-10-exists
    type: vlan_exists
    device: sw1
    expected:
      vlan_id: 10

  - id: pc1-can-reach-pc2
    type: ping
    device: pc1
    target: 10.0.20.10
    expected:
      reachable: true
```

POC ships four rule type handlers: `interface_state`, `ospf_neighbor`, `vlan_exists`, `ping`. New rule types are new handler classes plus (sometimes) a new method on the device driver interface. The engine itself does not change.

### Execution flow

1. Engine looks up `device: r1` → asks orchestrator for `DeviceEndpoint` → asks driver factory for a driver instance
2. Engine calls the appropriate driver method (`get_interfaces()`, `get_ospf_neighbors()`, `ping()`)
3. Engine compares actual to expected and records pass/fail with a human-readable reason (e.g. "Expected OSPF neighbor r2 in state Full, got Init")
4. Results stream over WebSocket as each check completes — the user sees checks light up green/red live, not a wall of results at the end

### Persistence

Every validation run is persisted in Postgres with timestamps, per-check pass/fail, and the actual values returned. This becomes the foundation for "show me my last 5 attempts" and progress tracking.

---

## 7. Fault Injection Engine

Faults are **declarative**, defined per-lab in YAML, and they fire through the **same driver layer** as validation. No vendor syntax in the injector.

### POC fault scenario

```yaml
# labs/healthcare-secure-infra/faults/core-link-down.yaml
id: core-link-down
name: Core link failure between R1 and R2
description: |
  A flapping fiber on the R1↔R2 link causes OSPF adjacency to drop.
  Diagnose and restore.
trigger:
  delay_seconds: 30      # fires 30s after training phase begins
actions:
  - type: shutdown_interface
    device: r1
    interface: eth1
expected_resolution:
  checks:
    - type: interface_state
      device: r1
      interface: eth1
      expected: { admin_up: true, oper_up: true }
    - type: ospf_neighbor
      device: r1
      expected: { neighbor: r2, state: Full }
emits_ticket:
  title: "OSPF adjacency down between R1 and R2"
  severity: high
  body: |
    Monitoring detected loss of OSPF adjacency on the core link.
    Investigate and restore connectivity.
```

### Execution flow

1. Lab transitions to `faulted` state. Scheduler fires the trigger after the configured delay
2. Each `action` resolves to a driver method call (e.g. `shutdown_interface(r1, eth1)`)
3. Engine writes a row to the `tickets` table (POC stores it; cohort mode will assign and route it)
4. Engine emits a `fault_fired` event over WebSocket — the NOC dashboard reacts (alert lights up, link goes red)
5. The user works the fault. When they think they have fixed it, they click "Resolve" → engine runs the `expected_resolution` checks (same machinery as validation) → marks ticket resolved or failed

The resolution checks reuse the validation engine. There is no duplicate logic between the two engines.

---

## 8. Frontend

### Layout

Three primary panels in one workspace, resizable, NOC-console feel:

```
┌──────────────────────────────────────────────────────────────┐
│  [NetOps Range]   Lab: Healthcare Secure Infra   [Submit]    │
├─────────────────────────────┬────────────────────────────────┤
│                             │                                │
│   TOPOLOGY CANVAS           │   INSTRUCTIONS / TERMINAL      │
│   (React Flow + custom      │                                │
│    gamified nodes)          │   Tab 1: Step-by-step          │
│                             │   instructions (markdown)      │
│   • Nodes glow when up      │                                │
│   • Links pulse when        │   Tab 2: Device terminal       │
│     traffic flows           │   (xterm.js, opens when user   │
│   • Click node → terminal   │   clicks a node — proxies SSH  │
│   • Status LEDs + labels    │   over WebSocket)              │
│                             │                                │
├─────────────────────────────┴────────────────────────────────┤
│   NOC DASHBOARD (collapsible)                                │
│   Link util bars · Interface state · Active alerts · Tickets │
└──────────────────────────────────────────────────────────────┘
```

### Tech stack

- **React 18 + Vite + TypeScript**
- **React Flow** for the topology canvas with custom node components — no generic boxes; routers are stylized SVG components with status LEDs, glow effects, hover animations
- **Framer Motion** + **Lottie** for gamified animations (status pulses, transition effects, hover responses)
- **Tailwind** + **shadcn/ui** for non-canvas UI (panels, modals, buttons, forms)
- **xterm.js** for the in-browser device terminal
- **Native WebSocket client** for telemetry, fault events, validation progress, and terminal proxy
- **Zustand** for client state, **TanStack Query** for server state — no Redux

### Aesthetic

Dark NOC by default. Grafana meets Data Center Tycoon. Polished from week one. The drag-and-drop builder is future scope, but the topology renderer is built today and the visual quality bar is set today.

### Critical interaction loop the POC must nail end-to-end

1. User opens lab → topology renders → instructions panel shows step 1
2. User clicks `r1` → terminal panel opens → user is SSH'd into r1 → configures it per instructions
3. User clicks Submit → validation runs → checks light up green/red live → pass screen or specific failure list
4. Training phase begins → fault fires after 30s → topology shows the failed link in red, NOC dashboard fires an alert, ticket appears
5. User diagnoses, fixes the issue, clicks Resolve → resolution checks run → success screen

If that loop works smoothly, the POC succeeds.

---

## 9. Data Model (Postgres)

POC schema. All `user_id` columns exist from day one but are populated with a hardcoded value during the POC; they become real foreign keys when auth lands.

```sql
-- Users (POC: one row, hardcoded; future: real auth)
CREATE TABLE users (
    id              UUID PRIMARY KEY,
    email           TEXT UNIQUE NOT NULL,
    role            TEXT NOT NULL CHECK (role IN ('engineer','program_manager','observer')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Lab definitions (loaded from disk on startup, cached here for joins)
CREATE TABLE labs (
    id              TEXT PRIMARY KEY,            -- e.g. "healthcare-secure-infra"
    name            TEXT NOT NULL,
    difficulty      TEXT NOT NULL,
    estimated_minutes INT,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- A spawned instance of a lab
CREATE TABLE lab_instances (
    id              UUID PRIMARY KEY,
    lab_id          TEXT NOT NULL REFERENCES labs(id),
    owner_user_id   UUID NOT NULL REFERENCES users(id),
    status          TEXT NOT NULL,               -- created, provisioning, running, validating, faulted, resolving, passed, failed, destroyed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    destroyed_at    TIMESTAMPTZ
);

-- M:N user↔lab_instance relationship — POC always 1:1, cohort mode uses this
CREATE TABLE lab_instance_members (
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            TEXT NOT NULL,
    PRIMARY KEY (lab_instance_id, user_id)
);

-- Devices belonging to a running instance
CREATE TABLE devices (
    id              UUID PRIMARY KEY,
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    name            TEXT NOT NULL,               -- e.g. "r1"
    vendor          TEXT NOT NULL,               -- e.g. "vyos"
    mgmt_ip         INET NOT NULL,
    mgmt_port       INT NOT NULL,
    username        TEXT NOT NULL,
    password_secret_key TEXT NOT NULL            -- env var key name; resolved at driver-construction time. POC: env var. Future: AWS Secrets Manager. Never plaintext in DB.
);

-- Validation runs and per-check results
CREATE TABLE validation_runs (
    id              UUID PRIMARY KEY,
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    status          TEXT NOT NULL                -- running, passed, failed
);

CREATE TABLE validation_check_results (
    id              UUID PRIMARY KEY,
    validation_run_id UUID NOT NULL REFERENCES validation_runs(id),
    check_id        TEXT NOT NULL,               -- from validation.yaml
    check_type      TEXT NOT NULL,
    passed          BOOLEAN NOT NULL,
    actual          JSONB,
    expected        JSONB,
    reason          TEXT
);

-- Fault scenario runs
CREATE TABLE fault_runs (
    id              UUID PRIMARY KEY,
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    fault_id        TEXT NOT NULL,               -- from fault YAML
    fired_at        TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    status          TEXT NOT NULL                -- pending, fired, resolved, failed
);

-- Tickets emitted by faults (POC writes them, doesn't render a queue yet)
CREATE TABLE tickets (
    id              UUID PRIMARY KEY,
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    fault_run_id    UUID REFERENCES fault_runs(id),
    title           TEXT NOT NULL,
    body            TEXT,
    severity        TEXT NOT NULL,
    status          TEXT NOT NULL,               -- open, in_progress, resolved, closed
    assigned_user_id UUID REFERENCES users(id),  -- always NULL in POC
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ
);

-- Telemetry snapshots (POC: simple periodic samples)
CREATE TABLE telemetry_snapshots (
    id              BIGSERIAL PRIMARY KEY,
    lab_instance_id UUID NOT NULL REFERENCES lab_instances(id),
    device_name     TEXT NOT NULL,
    captured_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    payload         JSONB NOT NULL               -- interface stats, ospf state, etc.
);
```

---

## 10. CI/CD and Deployment

### Branch model

- `main` — production, protected, requires manual approval to deploy
- `dev` — active development, auto-deploys to AWS staging on merge
- `feature/*`, `fix/*` — short-lived, merge to `dev` via PR

### CI (every PR to `dev` or `main`)

**Backend:**
- `flake8`
- `black --check`
- `pytest` with coverage gate at **80% minimum**
- `mypy` on `drivers/` and `orchestrator/` (the architecturally critical layers)

**Frontend:**
- `eslint`
- `tsc --noEmit`
- `vite build`
- `vitest` unit tests

**Lab content:**
- YAML schema validation for every `lab.yaml`, `validation.yaml`, and fault file (a malformed lab cannot merge)

### CD

- **Merge to `dev`** → builds Docker images → pushes to GitHub Container Registry → SSHes into the EC2 staging instance → `docker compose pull && docker compose up -d` → runs a smoke test (spawn POC lab, validate it boots, destroy it)
- **Merge to `main`** → same flow but **gated on manual approval** in the GitHub Environment

### Secrets management

- All secrets live in GitHub Actions Secrets and on the EC2 host via systemd `EnvironmentFile=`
- Never in code, never in committed `.env` files
- POC needs: `EC2_SSH_KEY`, `POSTGRES_PASSWORD`, `GHCR_TOKEN`, `LAB_DEFAULT_ADMIN_PASSWORD` (the password the platform sets on devices it provisions)

### AWS deployment shape (POC)

| Item | Detail |
|---|---|
| Instance | 1× EC2 `t4g.small` (ARM, 2 vCPU, 2 GB RAM) |
| Storage | 20 GB EBS gp3 |
| Database | Postgres in a Docker container on the same instance (no RDS for POC) |
| Frontend serving | Same instance, behind nginx |
| Estimated cost | ~$15/month after free tier; ~$3/month during the 12-month free tier |
| Promotion path | Postgres → RDS, frontend → S3+CloudFront, when multi-user lands |

---

## 11. Repository Structure

```
netopsrange/
├── CLAUDE.md                            # session bootstrap (created after spec approval)
├── README.md                            # project overview, local dev, manual GitHub steps
├── .gitignore
├── docker-compose.yml                   # local dev: postgres, api, frontend, containerlab host
├── pyproject.toml
├── requirements.txt
├── plans/
│   └── PLAN.md                          # high-level architectural overview, links to this spec
├── docs/
│   ├── FUTURE-FEATURES.md               # already exists
│   └── superpowers/
│       └── specs/
│           └── 2026-04-13-netops-range-poc-design.md   # this file
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── ci.yml
│       ├── cd-staging.yml
│       └── cd-production.yml
├── backend/
│   ├── app/
│   │   ├── main.py                      # FastAPI app entrypoint
│   │   ├── api/                         # REST + WebSocket route handlers
│   │   ├── db/                          # SQLAlchemy models + migrations (alembic)
│   │   ├── drivers/
│   │   │   ├── base.py                  # DeviceDriver ABC
│   │   │   ├── factory.py
│   │   │   ├── vyos_driver.py
│   │   │   └── frr_driver.py
│   │   ├── orchestrator/
│   │   │   └── lab_orchestrator.py      # Containerlab wrapper
│   │   ├── validation/
│   │   │   ├── engine.py
│   │   │   └── handlers/                # one file per rule type
│   │   ├── faults/
│   │   │   ├── engine.py
│   │   │   └── scheduler.py
│   │   └── telemetry/
│   │       └── collector.py             # periodic device polling, writes snapshots
│   └── tests/
│       ├── unit/
│       └── integration/                 # spin up real containerlab topologies
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── topology/                # React Flow custom nodes, edges, animations
│   │   │   ├── terminal/                # xterm.js panel
│   │   │   ├── instructions/            # markdown panel
│   │   │   ├── noc/                     # dashboard widgets
│   │   │   └── ui/                      # shadcn primitives
│   │   ├── hooks/
│   │   ├── stores/                      # Zustand
│   │   └── api/                         # REST + WebSocket clients
│   └── tests/
└── labs/
    └── healthcare-secure-infra/
        ├── lab.yaml
        ├── topology.clab.yaml
        ├── instructions.md
        ├── validation.yaml
        └── faults/
            └── core-link-down.yaml
```

---

## 12. POC Acceptance Criteria

The POC is **done** when, on the deployed staging instance:

1. The user opens the platform and sees one lab listed: Secure Healthcare Infrastructure Environment.
2. Clicking "Start Lab" spawns the topology in under 60 seconds. The 5 devices appear on the topology canvas with status LEDs going green as they boot.
3. Clicking a device opens an in-browser terminal SSH'd into that device. The user can run real commands.
4. The instructions panel walks the user step by step through configuring all 5 devices.
5. Clicking "Submit" runs the validation engine. Each check streams its result to the canvas live (green/red). On a fully correct configuration, all checks pass within 30 seconds.
6. Validation passing transitions the lab to the training phase. After 30 seconds, the fault fires: R1↔R2 OSPF adjacency drops. The link goes red on the canvas, the NOC dashboard fires an alert, a ticket row appears in the database.
7. The user diagnoses and resolves the fault. Clicking "Resolve" re-runs the resolution checks. On success, the lab transitions to `passed` state and shows a success screen.
8. CI passes: lint clean, tests pass, coverage ≥ 80%, lab YAML validates.
9. Merging to `dev` deploys to staging automatically. Merging to `main` requires manual approval and deploys to "production" (same EC2 in POC).
10. The architectural rule holds: no vendor-specific syntax exists outside the `drivers/` directory. (Enforced by code review and a CI grep check.)

If all ten criteria are met, we have proven the entire teaching loop end to end on real infrastructure with a real validation engine and real fault injection. Everything else in [docs/FUTURE-FEATURES.md](../../FUTURE-FEATURES.md) becomes additive work on a foundation that already works.

---

## 13. Open Questions

None at spec time. All questions raised during brainstorming were resolved before this document was written. New questions that surface during implementation will be resolved via the standard plan-update flow, not by modifying this spec.

---

## 14. Self-Review Notes (2026-04-13)

This spec was self-reviewed immediately after writing. Findings and fixes:

- **Placeholder scan:** One vague phrase ("exact switch image decided during implementation") was tightened to specify the Open vSwitch + FRR custom image at `images/multilayer-switch/` and to clarify that end-host PCs use plain Alpine without a driver.
- **Internal consistency:** Verified that the POC topology (2× VyOS, 1× FRR-on-OvS switch, 2× Alpine PCs) maps cleanly to the two driver implementations shipped in POC (`VyOSDriver`, `FRRDriver`).
- **Scope check:** This spec describes one lab, one fault, one end-to-end loop, and the foundational layers. Single implementation plan, no decomposition needed.
- **Ambiguity check:** `password_secret` was renamed to `password_secret_key` and clarified as an env-var key name that is resolved at driver-construction time. No plaintext ever lives in the database.
- **Architectural rule check (no vendor syntax outside drivers/):** Made explicit as POC acceptance criterion #10 and reinforced as a CI grep check.
