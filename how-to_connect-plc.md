<p align="center">
  <img src="docs/assets/weintekusa-logo-horizontal.png" alt="WeintekUSA logo" width="240" />
</p>

<h1 align="center">Connect the Universal Virtual PLC Trainer to a PLC</h1>

<p align="center">
  <strong>Bring your own PLC logic into the virtual workstation.</strong><br />
  Connect the trainer to a CODESYS PLC runtime using a Node.js bridge and Modbus TCP.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-Beta-0078F8?style=flat-square" alt="Beta release" />
  <img src="https://img.shields.io/badge/Connection-External_PLC-022E68?style=flat-square" alt="External PLC connection" />
  <img src="https://img.shields.io/badge/Protocol-Modbus_TCP-0078F8?style=flat-square" alt="Modbus TCP" />
  <img src="https://img.shields.io/badge/Bridge-Node.js_22%2B-022E68?style=flat-square" alt="Node.js 22 or later" />
  <img src="https://img.shields.io/badge/TCP_port-502-0078F8?style=flat-square" alt="TCP port 502" />
</p>


<p align="center">
  <a href="#before-you-start"><strong>Requirements</strong></a> &nbsp;·&nbsp;
  <a href="#start-the-bridge-service">Start the bridge</a> &nbsp;·&nbsp;
  <a href="#configure-the-plc-in-codesys">Configure CODESYS</a>
</p>
<p align="center">
  <a href="#verify-the-connection">Verify</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="#beta-testing-and-feedback">Feedback</a>
</p>

---

## Overview

**External PLC mode** lets a program running in a PLC read the trainer's virtual field wiring and control its outputs. The trainer still models the bench's electrical connections, but **your PLC program—not the trainer's built-in simulation—determines the output logic**.

| **1. Start the bridge** | **2. Configure the PLC** | **3. Verify the I/O** |
| :--- | :--- | :--- |
| Run the Node.js service and connect the trainer. | Have CODESYS poll the bridge as a Modbus TCP client. | Operate the virtual bench and compare its I/O with the PLC. |

### How the connection works

```mermaid
flowchart LR
    T["Virtual PLC Trainer<br/>(browser)"] <-->|"Virtual I/O exchange"| B["Bridge service<br/>Modbus TCP server · port 502"]
    B <-->|"PLC reads inputs<br/>and writes outputs"| P["CODESYS PLC runtime<br/>Modbus TCP client"]
    classDef navy fill:#022E68,color:#FFFFFF,stroke:#0078F8,stroke-width:2px;
    classDef blue fill:#0078F8,color:#FFFFFF,stroke:#022E68,stroke-width:2px;
    class T,P navy;
    class B blue;
```

A browser cannot open the raw TCP socket required for this connection, and the PLC needs to poll a Modbus TCP server. The **bridge** handles that communication: it exposes the trainer's I/O image on **TCP port 502**, serves input values to the PLC, and sends the PLC's coil writes back to the trainer.

> [!IMPORTANT]
> Configure **CODESYS as a Modbus TCP Client**, not a server. Start the bridge **before** attempting to connect the PLC. Use a trusted local network for testing; do not expose the Modbus TCP port directly to the internet.

## Before you start

| Requirement | Details |
| :--- | :--- |
| **Virtual PLC Trainer** | Open the trainer in a supported browser. No completed exercises are required. |
| **Bridge service** | Download the Node.js bridge from the [beta release](../../releases). The commands in this guide assume it is saved as `universal-plc-trainer-bridge.js`. No additional Node.js packages are required. |
| **Node.js** | Version **22 or later**. Verify with `node --version`. |
| **CODESYS** | **V3.5 SP22 Patch 5 (64-bit)** is recommended for the beta example project, along with the **CODESYS Control Win V3 x64** runtime on Windows. Earlier versions may also work; see [CODESYS version compatibility](#codesys-version-compatibility). |
| **Device package** | The appropriate Ethernet and **Modbus TCP Client** device descriptions and libraries must be installed and compatible with your CODESYS environment and runtime. |
| **Network** | TCP **port 502** (or a configured alternative) must be available on the computer running the bridge and accessible from the PLC runtime. |
| **Optional project** | [Download the CODESYS example project](codesys/universal-plc-trainer-codesys-v1.project) — a preconfigured project that simplifies the Modbus TCP setup. |

> [!NOTE]
> The bridge and Node.js are required for the external PLC connection described in this guide. CODESYS is used for the example PLC setup. The trainer's internal simulation works without any of them.

### CODESYS version compatibility

The recommended development environment for this beta release is **CODESYS V3.5 SP22 Patch 5 (64-bit)**. Using the same version is recommended when working with the provided example project to minimize configuration changes.

Earlier versions of CODESYS may also be used, provided the selected PLC runtime supports Modbus TCP Client communication. The trainer communicates through standard Modbus TCP and does not require a specific CODESYS development system version for communication.

Depending on the installed version, additional configuration of CODESYS libraries, library placeholders, device descriptions, and compiler settings may be necessary. If the example project opens but reports missing or incompatible dependencies, review the **Library Manager** and device tree, install or select compatible versions, and rebuild the application before downloading it to the PLC.

If your version cannot open the provided `.project` file, use the recommended CODESYS version or follow **Option B — Configure your own CODESYS project** under [Configure the PLC in CODESYS](#configure-the-plc-in-codesys) to recreate the configuration in your installed version. If you have access to a CODESYS version that can open the example project, you may also try saving a separate copy in an older project format using **File → Save As**. This does not guarantee that all project dependencies will be compatible.

Older CODESYS releases have not been individually verified for this beta release.

## Start the bridge service

**1. Download `universal-plc-trainer-bridge.js`, then open a terminal** in the folder containing the file.

In VS Code: **File → Open Folder…**, select the folder holding the file, then open a terminal with **Terminal → New Terminal** (`` Ctrl+` ``). It starts in that folder already.

**2. Run the bridge:**

```bash
node universal-plc-trainer-bridge.js
```

The bridge prints its register map and starts listening on **port 502**. **Keep the terminal open:** closing it stops the bridge and disconnects the PLC.

> [!NOTE]
> **Port 502 may require elevated permissions on macOS and Linux.** If the bridge exits with
> `listen EACCES: permission denied`, start it on a higher port and point the PLC at that port
> instead — the bridge prints this suggestion itself:
> ```bash
> node universal-plc-trainer-bridge.js --modbus-port 5020
> ```
> Windows does not impose the same low-port privilege restriction.

> [!TIP]
> To check the bridge before involving a PLC, run `node universal-plc-trainer-bridge.js --demo`. It generates simulated inputs so you can watch values change without a browser or PLC attached.

**3. Connect the trainer to the bridge.** Open the trainer and select **EXTERNAL PLC**.

The status should now display **BRIDGE ONLY — NO PLC**. This means the trainer has reached the bridge; it is normal before the PLC starts polling.

| Trainer status | Meaning |
| :--- | :--- |
| **NO BRIDGE** | External mode is on, but the trainer cannot reach the bridge. Check that the bridge is still running in its terminal. |
| **BRIDGE ONLY — NO PLC** | The bridge is connected, but no PLC is polling yet. |
| **PLC POLLING** | A PLC is communicating with the bridge. |

## Configure the PLC in CODESYS

Choose **one** of the two setup paths below. Both result in the PLC polling the Node.js bridge.

If you are using **CODESYS Control Win V3 x64**, ensure that the runtime is installed and started on your Windows computer before scanning for the device or downloading the application. Use a dedicated test project or runtime for the virtual trainer rather than a controller operating physical equipment.

The CODESYS runtime acts as the **Modbus TCP Client**. In the device tree, the **Modbus TCP Server** node beneath it represents the *remote Node.js bridge*; it does not turn the PLC runtime into a server.

```text
Device (CODESYS Control Win V3 x64)
└── Ethernet
    └── Modbus TCP Client
        └── Modbus TCP Server (Node.js bridge)
```

<details open>
<summary><strong>Option A — Use the provided CODESYS project (recommended)</strong></summary>

The optional example `.project` file in the release is designed to provide a **Modbus TCP Client**, mapped I/O channels, and a simple test program that drives **DO0 from DI0**. Check that its device tree includes the remote **Modbus TCP Server** node shown above.

1. **Open the example project in CODESYS.** The recommended version for the beta example project is **CODESYS V3.5 SP22 Patch 5 (64-bit)**. If your installation prompts you to change the project environment, review the proposed changes and confirm that the selected libraries, devices, and compiler are compatible with your runtime. If you encounter compatibility issues, see [CODESYS version compatibility](#codesys-version-compatibility).
2. **Select your runtime.** Double-click **Device**, use **Scan Network**, and select the **CODESYS Control Win V3** runtime on your computer.
3. **Check the Ethernet adapter.** Under **Ethernet**, select the network interface used by the runtime.
4. **Configure the bridge endpoint.** Open the **Modbus TCP Server** node beneath **Modbus TCP Client**. Set its **Server IP address** to the computer running the bridge and its **Port** to `502` (or the alternate port selected when starting the bridge). If the bridge and runtime run on the same computer, use the loopback IP `127.0.0.1`.
5. **Confirm the I/O mappings and start the program.** Check the mapped channels, build the application, resolve any errors, log in to the selected runtime, download the application, and start the PLC program. The trainer status should change from **BRIDGE ONLY — NO PLC** to **PLC POLLING**.

**Next:** Skip the manual setup and go to [Verify the connection](#verify-the-connection).

</details>

<details>
<summary><strong>Option B — Configure your own CODESYS project</strong></summary>

1. **Add an Ethernet device**, if one is not already present, under your CODESYS controller in the device tree. Choose the network interface used by the runtime.
2. **Add a Modbus TCP Client** under **Ethernet**. This represents the PLC runtime initiating Modbus requests to the bridge.
3. **Add a Modbus TCP Server** beneath the **Modbus TCP Client**. This child device represents the *remote bridge* and is where you configure the endpoint and channels. CODESYS versions may use older Master/Slave names; this guide uses Client/Server terminology for clarity.
4. **Enter the bridge address.** Open the child **Modbus TCP Server** node, then set **Server IP address** to the computer running the bridge and **Port** to `502` (or your selected alternate port). Use `127.0.0.1` when the bridge and runtime are on the same computer.
5. **Configure the Modbus channels and I/O mapping.** On the server node, add channels for the signals your program uses and map them to PLC variables. For a basic test, configure a **Read Discrete Inputs** channel for **DI0** (function code 02, offset 0) and a coil-write channel for **DO0** (function code 05 or 15, offset 0). Configure the read and write channels for cyclic communication so the PLC continues to exchange I/O values with the bridge. Use the [register map](#modbus-register-map) below and the map printed at bridge startup.
6. **Create the test logic.** Read **DI0** and use it to control **DO0**. This verifies the communication before you add more advanced logic.
7. **Build, download, and run the program.** Confirm that the project compiles without errors, log in to your selected runtime, download the application, and start it. The trainer status should change from **BRIDGE ONLY — NO PLC** to **PLC POLLING**.

</details>

### Modbus register map

| Modbus address | Type | Signal | Data flow |
| :--- | :--- | :--- | :--- |
| `10001–10004` | Discrete input | **DI0–DI3** | PLC reads |
| `30001–30002` | Input register | **AI0–AI1** (raw counts) | PLC reads |
| `00001–00004` | Coil | **DO0–DO3** (DO2–DO3 spare) | PLC writes |
| `40001` | Holding register | **AO0** (reserved) | Not used in this version |

**Analog inputs:** AI0 and AI1 are provided as **raw counts**, not engineering units. Scale them in the PLC program using the trainer's documented scale, just as you would with a physical analog module.

> [!WARNING]
> **Check your register offsets.** The table uses conventional **1-based Modbus addresses**. CODESYS channel configuration may instead expect **0-based offsets**: for example, DI0 is **offset 0**, not `10001`. All-zero values or signals shifted by one address often indicate this mismatch.

## Verify the connection

Once the trainer says **PLC POLLING**, confirm that both sides see the same values.

1. **Operate the bench.** Select the push-button and pilot-light exercise, complete the required power and signal wiring, switch the trainer to **Operate** mode, and press its push button. If your test program copies **DI0 to DO0**, the pilot light should turn on while the button is held and turn off when it is released.
2. **Compare the I/O.** Open the trainer's **PLC & I/O** tab and watch the signal values change. Compare them with the corresponding values in CODESYS. Any disagreement may indicate an addressing or mapping problem.
3. **Return to internal mode when finished.** Press **EXTERNAL PLC** again. The trainer resumes its built-in simulation; you may leave the bridge running or stop it.

> [!TIP]
> If a coil changes in CODESYS but the pilot light does not respond, verify that the trainer is in **Operate** mode and that the output module and lamp are powered and wired correctly.

## Troubleshooting

If the setup does not behave as expected, expand the relevant section.

<details>
<summary><strong>Bridge and connection problems</strong></summary>

| Symptom | Likely cause and fix |
| :--- | :--- |
| **The bridge exits with a version or syntax error.** | Node.js may be older than **22**. Check `node --version` and update if needed. |
| **The address or port is already in use.** | Another process, such as a Modbus tool or a previous bridge instance, is holding **TCP port 502**. Close that process and restart the bridge. |
| **The bridge reports a permission error on startup.** | Port **502** may require elevated permissions on macOS and Linux. Start the bridge with `--modbus-port 5020` and point the PLC at that port instead. Windows does not impose the same low-port privilege restriction. |
| **The trainer shows NO BRIDGE after selecting EXTERNAL PLC.** | It cannot reach the bridge. Confirm the bridge is still running in its terminal, then check local firewall or browser restrictions. |
| **The trainer stays on BRIDGE ONLY — NO PLC.** | The PLC is not polling. Verify that the runtime is running, the bridge endpoint is configured on the **Modbus TCP Server** child node, and the client has an active polling channel. |
| **The connection drops during use.** | The bridge terminal may have closed, the computer may have slept, or the network path may have changed. Restart the bridge and select **EXTERNAL PLC** again. |

</details>

<details>
<summary><strong>CODESYS and runtime problems</strong></summary>

| Symptom | Likely cause and fix |
| :--- | :--- |
| **CODESYS cannot open the provided project.** | The project storage format may be newer than your installed CODESYS version. Try **V3.5 SP22 Patch 5 (64-bit)**, or manually configure your own project using Option B. |
| **A device in the tree is unresolved or missing.** | Install the required Ethernet and Modbus TCP device descriptions or select versions compatible with your CODESYS installation and runtime. Recheck the I/O mappings after changing devices. |
| **A library or library placeholder cannot be resolved.** | Open **Library Manager** and install the missing libraries or resolve the placeholders to compatible versions. Rebuild the application to check for errors. |
| **The project reports a compiler or version compatibility error.** | Review the project environment and select a compiler version supported by your development system and target runtime. If dependencies remain incompatible, use the recommended CODESYS version or recreate the project using Option B. |
| **CODESYS reports no gateway or cannot find the device.** | The project may still reference the original runtime. Open **Device → Scan network** and choose your local **Control Win V3** instance. |
| **The Modbus client is offline or times out.** | Check the **Server IP address** and port on the child **Modbus TCP Server** node, firewall access, and whether the bridge is running. |
| **The runtime stops after a period of operation.** | An unlicensed **CODESYS Control Win V3** runtime stops when its demo period expires. Restart the runtime. |

</details>

<details>
<summary><strong>Register mapping and bench behavior</strong></summary>

| Symptom | Likely cause and fix |
| :--- | :--- |
| **Values stay at zero or appear shifted by one address.** | Check for **0-based versus 1-based addressing**. See the warning under the register map. |
| **Coils are written but the bench does not respond.** | Switch the trainer to **Operate** mode. Confirm the output module's supply wiring and the device's return path; a coil write cannot energize an unpowered output. |

</details>

For other technical issues, email [support@weintekusa.com](mailto:support@weintekusa.com) with **what you did, what you expected, and what happened**. If possible, include your **CODESYS development system and runtime versions**, the **bridge's startup output**, and a screenshot of the trainer's **PLC & I/O** tab.

## Beta testing and feedback

The **Universal Virtual PLC Trainer V1** is available for beta testing. Feedback on the external PLC connection, bridge setup, and overall trainer experience is welcome.

- **[Submit an overall review](https://airtable.com/app4aD7d8dUZWlUT0/pagJbd1iTv8ijdDV0/form)** — Share your overall experience with the trainer, including usability and learning value.
- **[Report a fault or request a feature](https://airtable.com/app4aD7d8dUZWlUT0/pag2Yl2osVxjfeaaF/form?prefill_Version=Beta+1.0&hide_Version=true)** — Report a specific issue, unexpected behavior, or improvement idea.

## See also

| Resource | Purpose |
| :--- | :--- |
| [Getting-started guide](how-to_get-started.md) | Open the trainer and complete your first exercise. |
| [Application README](README.md) | Product overview, support contact, and general requirements. |
| [Browser compatibility](README.md#browser-compatibility) | Tested browsers, WebGL requirements, and current compatibility limitations. |
| **System tab (inside the trainer)** | Glossary, I/O address map, and simulation behavior. |

---

<p align="center"><sub>Universal Virtual PLC Trainer · Published by <strong>Weintek USA</strong></sub></p>
