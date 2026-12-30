# Nokia SR Linux Spanning Tree Protocol (RSTP) Lab

<a href="https://codespaces.new/andywhitaker/srl-rstp-lab?quickstart=1">
  <img src="images/run-in-codespaces.svg" width="320" alt="Open in GitHub Codespaces" />
</a>

A hands-on Containerlab topology demonstrating how to configure **Rapid Spanning Tree Protocol (RSTP)** on **Nokia SR Linux** `26.7.2` (`ghcr.io/nokia/srlinux:26.7.2`) switches (`ixr-d2l`), elect a deterministic Root Bridge, prevent Layer-2 loops automatically, and watch live failover & recovery in action.

- **`srl1`** is elected as the **STP Root Bridge** (`bridge-priority 4096`).
- **`srl2`–`srl5`** keep the default bridge priority (`32768`).
- **No manual link costs or port priorities** are configured — all inter-switch links use SR Linux defaults (`path-cost 10`, port `priority 128`).
- All 5 switches share a single Layer-2 broadcast domain (`mac-vrf` **`stp-lan`**) with an IRB interface (`irb0.1`, `10.0.0.1/24`–`10.0.0.5/24`) for live ping and failover testing.

---

## Lab Topology

![STP Lab Topology](images/stp-topology.jpg)

| Switch | STP Role | Bridge Priority | Bridge MAC | IRB Test IP | Inter-Switch Interfaces | Startup Config |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **`srl1`** | **Root Bridge** | **`4096`** | `02:00:00:00:00:01` | `10.0.0.1/24` | `e1-1` → `srl2:e1-1`, `e1-2` → `srl3:e1-1` | [configs/srl1.cfg](configs/srl1.cfg) |
| **`srl2`** | Non-Root | `32768` (default) | `02:00:00:00:00:02` | `10.0.0.2/24` | `e1-1` → `srl1:e1-1`, `e1-2` → `srl4:e1-1` | [configs/srl2.cfg](configs/srl2.cfg) |
| **`srl3`** | Non-Root | `32768` (default) | `02:00:00:00:00:03` | `10.0.0.3/24` | `e1-1` → `srl1:e1-2`, `e1-2` → `srl4:e1-2`, `e1-3` → `srl5:e1-1` | [configs/srl3.cfg](configs/srl3.cfg) |
| **`srl4`** | Non-Root | `32768` (default) | `02:00:00:00:00:04` | `10.0.0.4/24` | `e1-1` → `srl2:e1-2`, `e1-2` → `srl3:e1-2`, `e1-3` → `srl5:e1-2` | [configs/srl4.cfg](configs/srl4.cfg) |
| **`srl5`** | Non-Root | `32768` (default) | `02:00:00:00:00:05` | `10.0.0.5/24` | `e1-1` → `srl3:e1-3`, `e1-2` → `srl4:e1-3` | [configs/srl5.cfg](configs/srl5.cfg) |

The topology intentionally contains **two redundant Layer-2 loops**:
- **Loop 1:** `srl1 — srl2 — srl4 — srl3 — srl1`
- **Loop 2:** `srl3 — srl4 — srl5 — srl3`

Without Spanning Tree, broadcast frames (like ARP) would loop forever and take down the network.

---

## Project Structure

```text
.
├── .devcontainer/
│   └── devcontainer.json          # GitHub Codespaces devcontainer (Containerlab 0.84.0 + auto-deploy)
├── stp.clab.yml                   # Containerlab topology definition
├── stp.clab.yml.annotations.json  # Clean, minimal TopoViewer layout & Root Bridge highlight
├── configs/                       # Partial SR Linux startup configs (set / ... CLI format)
│   ├── srl1.cfg                   # Root Bridge (bridge-priority 4096)
│   ├── srl2.cfg
│   ├── srl3.cfg
│   ├── srl4.cfg
│   └── srl5.cfg
├── images/                        # Diagrams & Codespaces badge
│   ├── run-in-codespaces.svg
│   ├── stp-topology.jpg
│   ├── stp-converged.jpg
│   └── stp-failover.jpg
└── README.md
```

---

## Quick Start

### Option 1: GitHub Codespaces (1-Click, Auto-Deployed)

<a href="https://codespaces.new/andywhitaker/srl-rstp-lab?quickstart=1">
  <img src="images/run-in-codespaces.svg" width="320" alt="Open in GitHub Codespaces" />
</a>

1. Click the **Open in GitHub Codespaces** button above (or open [codespaces.new/andywhitaker/srl-rstp-lab](https://codespaces.new/andywhitaker/srl-rstp-lab?quickstart=1)).
2. GitHub opens **VS Code directly in your browser** on a slim **4-core / 16 GB RAM / 32 GB storage** Codespace (the smallest Codespaces tier that fits 5× SR Linux `ixr-d2l` nodes). **First launch takes a few minutes** while the bottom startup terminal pulls `ghcr.io/nokia/srlinux:26.7.2` and runs `clab deploy -t stp.clab.yml` to boot all 5 switches.
3. Once the startup terminal finishes, verify the nodes with:
   ```bash
   clab inspect -t stp.clab.yml
   ```
   Or open the **Containerlab** plugin in the left VS Code sidebar to explore the topology or launch **TopoViewer** (showing `srl1` highlighted as the Root Bridge).
4. Log into any switch CLI by either:
   - **Right-clicking a node** in the topology inside the **Containerlab** plugin and selecting **SSH**, or
   - Running `ssh admin@<node-name>` in the terminal (for example, `ssh admin@clab-stp-srl1`):
     ```bash
     ssh admin@clab-stp-srl1
     ```
   *(Or attach directly via Docker: `docker exec -it clab-stp-srl1 sr_cli`)*

> **Note:** Replace `srl1` with `srl2`–`srl5` as needed. When finished, stop billing by clicking **Codespaces** (bottom-left) → **Stop Current Codespace** to pause, or **Delete** it at [github.com/codespaces](https://github.com/codespaces) (`clab destroy` alone does not stop the Codespace).

### Option 2: Run Locally

#### Deploy the lab
```bash
clab deploy -t stp.clab.yml
```

#### Check running nodes
```bash
clab inspect -t stp.clab.yml
```

#### Log into any switch CLI
```bash
ssh admin@clab-stp-srl1
```
*(Or attach directly via Docker: `docker exec -it clab-stp-srl1 sr_cli`)*

> **Note:** Replace `srl1` with `srl2`–`srl5` as needed. All commands in the lab exercises below are run **directly from the SR Linux CLI prompt**.

#### Destroy the lab when finished
```bash
clab destroy -t stp.clab.yml --cleanup
```

> **Tip:** Open `stp.clab.yml` in the Containerlab VS Code extension (**TopoViewer**) to see the clean visual layout with `srl1` highlighted as the Root Bridge.

---

## How Spanning Tree Is Configured on Nokia SR Linux

Configuring STP on SR Linux uses just three clean building blocks (shown here from [configs/srl1.cfg](configs/srl1.cfg)):

### 1. Enable STP on every inter-switch bridged interface
We leave `path-cost`, `priority`, `port-number`, and `edge-port` completely untouched so SR Linux uses its defaults (`path-cost 10`, port `priority 128`).

```text
set / interface ethernet-1/1 description "to srl2:e1-1"
set / interface ethernet-1/1 admin-state enable
set / interface ethernet-1/1 subinterface 0 type bridged
set / interface ethernet-1/1 subinterface 0 admin-state enable
set / interface ethernet-1/1 subinterface 0 bridge-table stp admin-state enable
```

### 2. Enable STP inside the Layer-2 `mac-vrf`
```text
set / network-instance stp-lan type mac-vrf
set / network-instance stp-lan admin-state enable
set / network-instance stp-lan interface ethernet-1/1.0
set / network-instance stp-lan interface ethernet-1/2.0
set / network-instance stp-lan interface irb0.1
set / network-instance stp-lan protocols stp admin-state enable
# Static bridge MAC for deterministic lab tie-breakers (not needed in production)
set / network-instance stp-lan protocols stp bridge-address 02:00:00:00:00:01
```

> **Lab note:** `bridge-address` (`02:00:00:00:00:01`–`:05`) is set statically only so every deployment elects the exact same blocked ports without altering default costs or priorities—in production, SR Linux uses each switch's chassis MAC automatically.

### 3. Make `srl1` the Root Bridge *(configured on `srl1` only)*
```text
set / network-instance stp-lan protocols stp bridge-priority 4096
```

### 4. IRB interface for live L2 reachability testing *(no STP on IRB)*
```text
set / interface irb0 admin-state enable
set / interface irb0 subinterface 1 description "STP Lab L2 Test Interface"
set / interface irb0 subinterface 1 admin-state enable
set / interface irb0 subinterface 1 ipv4 admin-state enable
set / interface irb0 subinterface 1 ipv4 address 10.0.0.1/24

set / network-instance default type default
set / network-instance default admin-state enable
set / network-instance default interface irb0.1
```

> **Note:** On SR Linux, the `stp` protocol operates inside a `network-instance` of type `mac-vrf`, while IPv4 `irb0.1` is routed inside `network-instance default`. STP is **not** enabled on `irb0.1`.

---

## Step 1: Verify the Converged Spanning Tree

![Converged Spanning Tree](images/stp-converged.jpg)

Log into each switch CLI and run:

```text
show network-instance stp-lan bridge-table stp summary
```

For full counters, bridge IDs, designated bridges, and path costs (for example, on **`srl4`**):

```text
show network-instance stp-lan bridge-table stp all
```

### Expected Steady-State Output (Verified)

**On `srl1` (Root Bridge):**
```text
network instance          : stp-lan
oper-state                : up
bridge-id                 : 4096.0.02:00:00:00:00:01
designated-root           : 4096.0.02:00:00:00:00:01
bridge-priority           : 4096
root-port                 : 0
root-cost                 : 0

Interface                        : ethernet-1/1.0
Oper-state                       : up
Port-role                        : DESIGNATED
Port-state                       : FORWARDING
Oper-protocol                    : rstp

Interface                        : ethernet-1/2.0
Oper-state                       : up
Port-role                        : DESIGNATED
Port-state                       : FORWARDING
Oper-protocol                    : rstp
```

**On `srl4` (Loop 1 blocked on `e1-2`):**
```text
bridge-id                 : 32768.0.02:00:00:00:00:04
designated-root           : 4096.0.02:00:00:00:00:01
root-cost                 : 20

ethernet-1/1.0  ->  Port-role: ROOT        |  Port-state: FORWARDING
ethernet-1/2.0  ->  Port-role: ALTERNATE   |  Port-state: DISCARDING
ethernet-1/3.0  ->  Port-role: DESIGNATED  |  Port-state: FORWARDING
```

**On `srl5` (Loop 2 blocked on `e1-2`):**
```text
bridge-id                 : 32768.0.02:00:00:00:00:05
designated-root           : 4096.0.02:00:00:00:00:01
root-cost                 : 20

ethernet-1/1.0  ->  Port-role: ROOT        |  Port-state: FORWARDING
ethernet-1/2.0  ->  Port-role: ALTERNATE   |  Port-state: DISCARDING
```

### Summary of Converged Port Roles

| Switch | Root Cost | `ethernet-1/1.0` | `ethernet-1/2.0` | `ethernet-1/3.0` |
| :--- | :---: | :--- | :--- | :--- |
| **`srl1`** | `0` | `DESIGNATED` / `FORWARDING` | `DESIGNATED` / `FORWARDING` | — |
| **`srl2`** | `10` | `ROOT` / `FORWARDING` | `DESIGNATED` / `FORWARDING` | — |
| **`srl3`** | `10` | `ROOT` / `FORWARDING` | `DESIGNATED` / `FORWARDING` | `DESIGNATED` / `FORWARDING` |
| **`srl4`** | `20` | `ROOT` / `FORWARDING` | **`ALTERNATE` / `DISCARDING`** | `DESIGNATED` / `FORWARDING` |
| **`srl5`** | `20` | `ROOT` / `FORWARDING` | **`ALTERNATE` / `DISCARDING`** | — |

### Why were those two exact ports blocked?
1. **Loop 1 (`srl4:e1-2` blocked):** `srl4` has two equal-cost paths to `srl1` (cost `10 + 10 = 20` via either `srl2` or `srl3`). Because all non-root switches share priority `32768`, RSTP breaks the tie using the lowest sender **Bridge ID (MAC address)**. Since `srl2` (`:02`) is lower than `srl3` (`:03`), `srl4` picks `e1-1` (toward `srl2`) as its **Root Port** and puts `e1-2` (toward `srl3`) into **ALTERNATE / DISCARDING**.
2. **Loop 2 (`srl5:e1-2` blocked):** `srl5` reaches `srl1` at cost `20` via `srl3` (`e1-1`) versus cost `30` via `srl4` (`e1-2`), and on the `srl4 — srl5` segment `srl4` (`:04`) < `srl5` (`:05`). So `srl4:e1-3` stays **DESIGNATED / FORWARDING** while `srl5:e1-2` enters **ALTERNATE / DISCARDING**.

---

## Step 2: Verify Layer-2 Reachability

Log into **`srl5`** and ping the other switches across the converged spanning tree.

> **Important SR Linux tip:** Always specify `network-instance default` when pinging IRB interfaces, otherwise SR Linux uses the `mgmt` VRF by default.

```text
ping 10.0.0.1 network-instance default -c 5
ping 10.0.0.2 network-instance default -c 5
ping 10.0.0.3 network-instance default -c 5
ping 10.0.0.4 network-instance default -c 5
```

Verified result to `10.0.0.1` (`srl1`):
```text
5 packets transmitted, 5 received, 0% packet loss, time 4004ms
rtt min/avg/max/mdev = 3.548/5.284/9.997/2.398 ms
```

On any switch (for example, **`srl1`**), you can also inspect the learned MAC addresses in the bridge table:
```text
show network-instance stp-lan bridge-table mac-table all
```

---

## Step 3: Test Live STP Failover & Recovery

![RSTP Failover in Action](images/stp-failover.jpg)

### 1. Disable the active uplink `ethernet-1/2` on **`srl1`**
On the **`srl1`** CLI prompt:
```text
enter candidate
set / interface ethernet-1/2 admin-state disable
commit now
```

### 2. Inspect the reconverged spanning tree
On each switch CLI prompt (`srl1`–`srl5`), run:
```text
show network-instance stp-lan bridge-table stp summary
```

Look at what RSTP automatically did within seconds:

| Switch | Root Cost | `ethernet-1/1.0` | `ethernet-1/2.0` | `ethernet-1/3.0` |
| :--- | :---: | :--- | :--- | :--- |
| **`srl1`** | `0` | `DESIGNATED` / `FORWARDING` | `DISABLED` / `DISCARDING` *(down)* | — |
| **`srl2`** | `10` | `ROOT` / `FORWARDING` | `DESIGNATED` / `FORWARDING` | — |
| **`srl3`** | **`30`** *(was 10)* | `DISABLED` / `DISCARDING` *(down)* | **`ROOT` / `FORWARDING`** *(was DP)* | `DESIGNATED` / `FORWARDING` |
| **`srl4`** | `20` | `ROOT` / `FORWARDING` | **`DESIGNATED` / `FORWARDING`** *(unblocked!)* | `DESIGNATED` / `FORWARDING` |
| **`srl5`** | **`30`** *(was 20)* | **`ALTERNATE` / `DISCARDING`** *(was RP)* | **`ROOT` / `FORWARDING`** *(unblocked!)* | — |

Both previously blocked ports (`srl4:e1-2` and `srl5:e1-2`) automatically unblocked, and traffic from `srl5` to `srl1` seamlessly rerouted via **`srl5 → srl4 → srl2 → srl1`**!

### 3. Verify Layer-2 connectivity over the backup path
On the **`srl5`** CLI prompt:
```text
ping 10.0.0.1 network-instance default -c 5
```

Verified result during failover:
```text
5 packets transmitted, 5 received, 0% packet loss, time 4005ms
rtt min/avg/max/mdev = 4.083/4.908/6.643/0.916 ms
```

### 4. Restore `ethernet-1/2` on **`srl1`** and watch recovery
On the **`srl1`** CLI prompt:
```text
enter candidate
set / interface ethernet-1/2 admin-state enable
commit now
```

Wait a couple of seconds and re-check `show network-instance stp-lan bridge-table stp summary` — `srl1:e1-2` returns to `DESIGNATED / FORWARDING`, `srl4:e1-2` and `srl5:e1-2` return to `ALTERNATE / DISCARDING`, and pings continue with **0% packet loss**.

---

## Bonus Exercises

### 1. Capture live RSTP BPDUs
On the **`srl1`** CLI prompt, watch live RSTP BPDUs leaving `e1-1` (or open Wireshark via Edgeshark in TopoViewer):
```text
bash tcpdump -i e1-1 -c 5 -vv stp
```

### 2. Move the Root Bridge to `srl2`
Log into **`srl2`**, lower its bridge priority below `4096`, and observe every switch recalculate its Root Port:
```text
enter candidate
set / network-instance stp-lan protocols stp bridge-priority 0
commit now
```
Check `designated-root` on all 5 switches (`show network-instance stp-lan bridge-table stp summary`), then revert `srl2` back to the default priority:
```text
enter candidate
delete / network-instance stp-lan protocols stp bridge-priority
commit now
```
