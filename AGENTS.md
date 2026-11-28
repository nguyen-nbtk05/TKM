# Project Agent Instructions

## Project

This repository contains the campus network design assignment for Da Lat University (DLU), implemented in Cisco Packet Tracer.

The project covers 32 campus buildings, a three-layer Access–Distribution–Core architecture, a Data Center at the Library, restricted access to the university management system, a campus DMZ and simulated Internet access.

The main workflow is:

```text
Assignment Requirements
→ Network Design
→ Prototype Validation
→ Topology Deployment
→ Device Configuration
→ Verification
→ Report and Presentation
```

All work must satisfy the official assignment and its grading criteria. The objective is a correct, understandable and demonstrable network, not a general-purpose network automation platform.

---

## Core Technology

Use the established environment:

- NixOS
- Cisco Packet Tracer 9.0.1
- Codex
- MCP-Packet-Tracer (Mats2208) and MCP Control Center
- Cisco IOS CLI
- Markdown and Mermaid for design documentation, where appropriate
- Git for version control

Read the installed Packet Tracer skill before using MCP tools. Discover available tools, supported device models, interface names and command capabilities rather than guessing them.

Do not replace the simulator or introduce additional infrastructure without an approved requirement.

---

## Repository Structure

```text
campus-dlu/
├── AGENTS.md
├── README.md
├── PLAN.md
├── references/
│   ├── TKM.pdf
│   └── TKM.md
├── design/
│   ├── topology.md
│   ├── buildings.md
│   ├── vlan-ip.md
│   └── security.md
├── packet-tracer/
│   ├── campus-dlu.pkt
│   ├── configs/
│   └── checkpoints/
├── verification/
│   ├── checklist.md
│   ├── cli/
│   └── screenshots/
└── submission/
    ├── bao-cao.docx
    ├── bao-cao.pdf
    ├── thuyet-trinh.pptx
    ├── bang-phan-cong.xlsx
    └── tu-danh-gia.xlsx
```

This is the intended structure. Create files when their contents are needed; do not create empty deliverables or claim that planned files already exist. Retain the original assignment content if its filename differs from the example.

Keep the assignment in `references/`, approved design in `design/`, simulation artifacts in `packet-tracer/`, observed test evidence in `verification/`, and submission materials in `submission/`. `PLAN.md` is the single implementation roadmap.

Do not add top-level directories or parallel documentation structures without a concrete project need. Keep normal repository metadata, such as `.gitignore`, where appropriate.

---

## Scope and Complexity Control

Use MCP-Packet-Tracer directly for deployment, configuration and verification whenever practical. Prefer the smallest solution that satisfies the assignment without compromising correctness or reproducibility.

Do not introduce custom MCP clients, configuration generation frameworks, schema systems, automated test runners, CI/CD infrastructure, additional programming dependencies or alternative simulators without a demonstrated need and approval.

Do not add technologies merely to make the network appear more advanced. Treat optional improvements as proposals, not mandatory implementation work.

---

## Sources of Truth

Distinguish between mandatory requirements, intended design, actual implementation and verified behavior:

- The [official assignment and grading guide](references/TKM.pdf) governs requirements and grading. Preserve the PDF unchanged.
- The [Markdown excerpt](references/TKM.md) contains Sections 1, 3 and 5 for quick reference.
- `design/`: approved architecture, technical decisions and configuration intent.
- Live Packet Tracer project: current running topology and device state.
- `packet-tracer/`: saved simulation snapshots and exported configurations.
- `verification/`: observed results and supporting evidence.
- `PLAN.md`: work sequence and phase status.

The assignment governs project scope. Approved design governs implementation choices within that scope. Neither documentation nor a successful MCP response proves that a configuration works.

If the live state, saved project, design or assignment disagree, identify the discrepancy before modifying the affected network. Do not silently change a design document to legitimize an implementation error.

---

## Architecture Boundaries

### Access Layer

Responsible for endpoint connectivity, functional VLAN membership, access-port configuration, PortFast, BPDU Guard, port security and applicable access-layer isolation. Do not introduce unnecessary routing at Access.

### Distribution Layer

Responsible for aggregating Access switches by approved building clusters, controlled trunking, uplink redundancy and designated spanning-tree responsibilities. Implement SVI-based routing here only if selected by the approved design.

### Core Layer

Responsible for backbone connectivity, high-bandwidth redundant links and aggregation at the Library Data Center. Implement SVI-based routing here only if selected by the approved design.

### Data Center, DMZ and Internet

Keep the protected university management system separate from the campus DMZ. The DMZ must host `dlu.edu.vn` and be accessible from the entire campus. Place the simulated Internet Web Server `test.com` in a separate external subnet.

### Layer 3 Restrictions

Use SVI-based inter-VLAN routing and ACLs as required by the approved design. The campus routing device must have an active IPv4 default route (`0.0.0.0/0`) toward the simulated Internet. Provide a return path to the campus subnets, adding static routes where needed. Do not introduce OSPF, EIGRP, BGP, HSRP, complex WAN infrastructure or additional firewalls without explicit approval consistent with the assignment.

The number of switches, building clusters, device models and exact routing placement are design decisions, not fixed requirements unless approved.

---

## Shared Design Contracts

The four files in `design/` serve as shared design contracts:

| File | Responsibility |
| --- | --- |
| `topology.md` | Three-layer architecture, Data Center, device inventory, links, interface mapping, redundancy and service placement. |
| `buildings.md` | One entry per building covering known functions and cluster. Link each representative endpoint to its Access switch/port, its management access class from `security.md` and its acceptance test IDs. |
| `vlan-ip.md` | VLAN IDs, names, subnets, gateways, VTP, allowed trunk VLANs, STP roots, EtherChannel groups and minimal routing. |
| `security.md` | Authorized sources, protected services, access restrictions, ACL placement and direction, port security, and DMZ access policy. |

Do not maintain competing copies of the same design values. Reference the owning document instead.

Do not invent building names, physical distances, device capacities or interface availability. Record missing information and distinguish provisional assumptions from confirmed facts.

Before broad deployment, approve the design and validate critical switching and isolation assumptions in a small prototype.

If an approved contract must change, explain the reason, identify affected devices and tests, obtain approval, update the relevant design files and revalidate the affected implementation. Routine implementation within an approved design does not require approval for every command.

---

## Network Invariants

Preserve all applicable invariants and previously verified behavior during implementation. Requirements belonging to later phases may remain pending, but must not be marked complete prematurely.

The accepted network must satisfy the following:

- All 32 buildings are accounted for in the approved design and simulation mapping.
- The Access–Distribution–Core architecture is identifiable, with Core and Data Center aggregation at the Library.
- Device identifiers are unique; interface assignments do not conflict; host IP addresses do not duplicate within a subnet; distinct routed subnets do not overlap unintentionally.
- At least the required functional VLANs exist, with correct names, subnet assignments and access-port membership.
- Access–Distribution and Distribution–Core trunks carry only the VLANs required by the design.
- VTP distributes VLAN definitions within one domain using the approved password and Server/Client roles.
- Rapid-PVST runs for every campus VLAN, including the DMZ VLAN, on the switches carrying it. Each VLAN has a designated root at Core or Distribution, with appropriate protection on edge ports.
- Distribution–Core links, and inter-Core links if two Core switches are used, implement the required LACP/PAgP EtherChannel design. Member ports have compatible settings; do not bundle ports connected to independent switches as one channel without supported technology and approval.
- Port security and the management access policy are enforced.
- The campus DMZ and simulated Internet services remain reachable from the required user groups.

Use stable, meaningful device names such as `CORE-01`, `DIST-01` or a building-based Access-switch identifier. Numeric identifiers are valid when they distinguish actual devices or locations.

---

## Critical Security Contract

Only Building A1 and authorized Faculty Office endpoints may access the university management system. Other buildings and unauthorized user groups must be denied. This is a disqualifying requirement in the assignment.

Do not equate all lecturers or faculty-associated devices with authorized Faculty Office endpoints. Define authorization in `design/security.md` and map it to actual VLANs, interfaces and protected services.

Assign user-facing ports in the dedicated management-access VLAN only to authorized endpoints. Allow that VLAN on the trunks needed by the design and apply ACLs on routed paths to the protected service. A VTP client can list the management VLAN even when its uplink excludes traffic for that VLAN.

Verify both permitted and denied access to the actual protected service. Confirm that a denied test is caused by the intended policy rather than a disconnected link, incorrect addressing, missing route or unavailable server.

Any change to management VLANs, relevant trunks, ACLs, routing or protected services requires security regression testing before the affected checkpoint is accepted.

Perform all network tests inside the simulated environment. `dlu.edu.vn` and `test.com` refer to the assignment's simulated DNS and HTTP services, not public Internet targets.

---

## MCP Operation Rules

MCP tools can modify live Packet Tracer state. Treat state-changing calls as potentially persistent operations.

### Before Modification

1. Read the relevant design and installed Packet Tracer skill.
2. Call `pt_bridge_status` and inspect the current project and topology.
3. Confirm that the open project is the intended target, not an unrelated lab or accepted checkpoint.
4. Identify affected devices, actual interfaces and existing configurations.
5. Save a recoverable checkpoint before significant or risky changes.

### During Modification

- Use one topology-writing agent or session at a time.
- Deploy and configure in small, coherent batches. Prefer supported MCP tools and IOS CLI.
- Do not assume that a device model supports every IOS command or that all models share the same ports.
- Inspect current state before retrying a failed or partially completed operation. Do not blindly repeat device creation or configuration commands.
- Do not delete or reset devices, remove links, replace an open project, or overwrite accepted artifacts without authorization. Controlled fault tests must follow their approved test and recovery procedure.
- Do not bypass supported MCP tools with raw scripting merely for convenience.
- If a tool or command is unsupported, record the limitation and use a supported method consistent with the approved design. Escalate if a design change is necessary.

### After Modification

Inspect the resulting topology, configuration and operational state. Check rejected commands or tool verification fields where available. Run the relevant acceptance and regression tests, then record the result and save the checkpoint when appropriate.

A successful bridge connection, tool response or configuration command is not sufficient evidence of functional success.

---

## Verification Rules

`verification/checklist.md` is the single acceptance checklist. Each test must identify its requirement, target devices or endpoints, expected result, observed result, status and evidence reference.

| Area | Minimum verification |
| --- | --- |
| Topology | Trace all 32 buildings to their representative endpoints and test IDs. Verify device inventory, links and three-layer architecture. |
| VLAN and Trunk | Check user-port membership and the operational allowed VLAN list on each trunk, including management VLAN restrictions. |
| VTP | Verify domain, roles and authentication settings. Show that a client learns a VLAN ID and name from the server. |
| Rapid-PVST | Compare expected and observed Root Bridge for every campus VLAN, including the DMZ. Verify port roles and edge-port protection with PortFast and BPDU Guard. |
| EtherChannel | Operational port-channel, bundled member links and link-failure recovery. |
| Port Security | Configuration and representative enforcement behavior. |
| Management Isolation | A1 and authorized Faculty Office endpoints reach the protected service. Verify the intended denial for unauthorized endpoints with working campus connectivity. |
| Inter-VLAN Routing | Record both endpoint IP addresses and VLAN IDs and the observed ping replies on a permitted path between two different VLANs. |
| Campus DMZ | Required campus endpoints resolve and open `dlu.edu.vn`, displaying the exact assigned content. |
| Simulated Internet | Verify the active campus default route and return path. Required campus endpoints resolve and open `test.com`, displaying the exact assigned content. |
| Persistence | The accepted `.pkt` opens correctly and retains required behavior. |

Required Web Server content must match the assignment exactly:

- `dlu.edu.vn`: “Xin chào DLU - Bạn đang học môn thiết kế mạng”
- `test.com`: “Xin chào Internet, bạn đã truy cập Internet thành công”

Use appropriate CLI commands, ping, service-access tests and screenshots. Verify all building mappings and required access paths, including different authorization groups. Do not infer campus-wide reachability from a single successful PC test. Ping alone does not prove DNS, HTTP or ACL behavior.

Allow reasonable protocol convergence and ARP resolution before interpreting transient failures. Record actual observations; do not invent timing or performance measurements. Restore temporary changes after resilience or security tests and verify the normal state.

Use `PASS`, `FAIL`, `BLOCKED`, `ERROR` or `NOT_RUN` consistently. Only mark `PASS` when sufficient evidence supports the expected behavior. Missing evidence, unavailable tools and unexecuted tests are not passes.

Run targeted tests after each configuration batch and the full mandatory checklist before final acceptance.

---

## Checkpoint and Recovery Rules

Use `packet-tracer/checkpoints/` for recoverable phase snapshots, for example:

```text
campus-prototype.pkt
campus-backbone.pkt
campus-switching.pkt
campus-services.pkt
```

Save checkpoints before risky changes and after verified phases, not after every individual command. Never overwrite an accepted checkpoint. Use meaningful names and distinguish incomplete recovery snapshots from verified phases in `PLAN.md`.

`packet-tracer/campus-dlu.pkt` is the main deliverable. Do not treat it as accepted until final verification passes.

Keep device configuration exports in `packet-tracer/configs/`, preferably one file per device. Identify the snapshot associated with verification evidence and record the SHA-256 checksum of the accepted deliverable. If the accepted file changes, rerun the affected tests and record new evidence rather than reusing an earlier acceptance claim.

If a significant change fails, stop further dependent work, inspect the actual state, and recover from a known checkpoint when necessary. Preserve evidence of the failure and verify the recovered state.

---

## Branch and Commit Rules

If the repository uses `develop`, treat it as the integration branch. Use focused feature, fix, test or documentation branches when collaboration or isolation requires them. Do not create branches for every individual configuration command or name branches after team members.

A live Packet Tracer session does not become isolated when a Git branch changes. Explicitly identify the associated `.pkt` before switching workstreams. Do not attempt to merge conflicting binary simulation files as if they were text files.

Review changes and commit only coherent checkpoints when the relevant tests pass and committing is authorized. Keep design, simulation, configuration and evidence consistent. Do not push, merge, delete branches or discard another member's work without authorization.

Do not commit MCP tokens, real credentials, proprietary installers, cache files or unnecessary temporary snapshots. Keep the required lab VTP password separate from any real credential.

---

## Documentation Rules

Keep permanent documents focused on their responsibilities. Describe the current approved design, implemented behavior, verification method, results and limitations. Do not append implementation diaries, temporary work identifiers or duplicated technical tables.

Write Markdown prose with one physical line per paragraph and a blank line between paragraphs. Preserve lists, tables, diagrams and code blocks. Do not reformat raw CLI evidence.

Write the final report in clear academic Vietnamese, using natural Vietnamese terminology and explaining unavoidable technical terms on first use. Preserve exact device names, IP addresses, commands, technical identifiers and observed outputs where needed for reproduction.

Distinguish proposed design, actual configuration, simulation evidence and real-world deployment claims. Never invent test results, measurements, screenshots, building information or team contributions. The report and presentation must reflect the accepted simulation.

For submission, follow Sections 3 and 4 of the assignment for team forms, Section 6 for the presentation and backup demo (recording or CLI screenshots), and Section 8 for the approximately 30-page report. Each team member supplies and confirms their own contribution assessment.

---

## Project Roadmap and Agent Working Procedure

`PLAN.md` maintains the following technical implementation phases:

1. Requirements analysis and network design.
2. Topology deployment, including a small prototype validation before broad deployment.
3. Switching configuration.
4. Management isolation, DMZ and simulated Internet services.
5. Full verification and simulation acceptance.

Each phase records its objective, scope, dependencies, outputs, completion criteria, status and unresolved limitations. Follow the phase dependencies and acceptance gates in `PLAN.md` without assigning calendar targets. The plan ends at technical simulation acceptance; report writing, presentation and team forms are outside its scope and remain separate assignment obligations. Do not create a separate roadmap for temporary work.

Before starting a task:

1. Read this file, `PLAN.md`, the relevant assignment sections and design documents.
2. Identify the current phase, task scope and applicable acceptance tests.
3. Resolve design conflicts and identify missing information before dependent implementation.
4. For simulation work, inspect MCP connectivity and live state; save a checkpoint if needed.
5. Implement the smallest coherent change within the approved design.
6. Read back the result and run relevant positive, negative and regression tests.
7. Save the relevant artifacts and actual evidence; update the checklist and phase status.
8. Review the changes and commit only when the checkpoint is coherent and authorized.

Documentation-only tasks do not require live MCP access unless they make new claims about the simulation. Use existing verified evidence or identify the claim as unverified.

If verification fails or an assignment conflict is discovered, do not mark the task complete. Surface the issue, its evidence and the available recovery or design options.

---

## Final Acceptance

Technical implementation is complete only when:

- Every mandatory assignment requirement is mapped to the implemented design and supporting evidence.
- The 32-building campus mapping and three-layer topology are complete, with Data Center aggregation at the Library.
- Required VLAN, Trunk, VTP, Rapid-PVST, EtherChannel and port-security behavior is verified.
- Critical management isolation passes both authorized and unauthorized access tests.
- Both simulated websites resolve and display the exact required content from the required campus access paths.
- Redundancy and relevant recovery behavior have been tested within the approved design.
- `packet-tracer/campus-dlu.pkt` has been saved, reopened and verified, with matching evidence and checksum.
- The full mandatory checklist passes. Any outstanding limitation is disclosed and does not silently waive a mandatory requirement.

Academic submission remains a separate obligation: the report, presentation and team forms in `submission/` must satisfy the assignment and reflect the accepted simulation. Completing the technical plan does not imply completion of those deliverables.

Do not claim completion or an expected grade merely because a file exists or MCP reports success.
