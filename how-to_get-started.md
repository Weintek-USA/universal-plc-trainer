<p align="center">
  <img src="docs/assets/weintekusa-logo-horizontal.png" alt="WeintekUSA logo" width="240" />
</p>

<h1 align="center">Getting Started with the Universal Virtual PLC Trainer</h1>

<p align="center">
  <strong>Your first circuit, from wiring to working.</strong><br />
  Open the 3D workstation, connect a push button and pilot light, and watch the built-in PLC simulation respond.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-Beta-0078F8?style=flat-square" alt="Beta release" />
  <img src="https://img.shields.io/badge/Mode-Internal_simulation-022E68?style=flat-square" alt="Internal simulation mode" />
  <img src="https://img.shields.io/badge/Installation-Not_required-0078F8?style=flat-square" alt="No installation required" />
  <img src="https://img.shields.io/badge/Physical_PLC-Not_required-022E68?style=flat-square" alt="Physical PLC not required" />
  <img src="https://img.shields.io/badge/Start_with-Exercise_1-0078F8?style=flat-square" alt="Start with Exercise 1" />
</p>

<p align="center">
  <a href="#before-you-start"><strong>Requirements</strong></a> &nbsp;·&nbsp;
  <a href="#open-the-trainer">Open the trainer</a> &nbsp;·&nbsp;
  <a href="#complete-your-first-exercise">First exercise</a>
</p>
<p align="center">
  <a href="#troubleshooting">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="#beta-testing-and-feedback">Feedback</a> &nbsp;·&nbsp;
  <a href="#see-also">More guides</a>
</p>

<p align="center">
  <a href="docs/assets/trainer-workstation-exercise1.png">
    <img src="docs/assets/trainer-workstation-exercise1.png" alt="Universal Virtual PLC Trainer 3D workstation with Exercise 1 selected, showing a power supply, PLC modules, and learning panel" width="650" />
  </a>
</p>

<p align="center"><sub>Figure 1. Universal Virtual PLC Trainer workstation with Exercise 1 selected. The learning panel guides students through wiring the 24 VDC power supply to the terminal block.</sub></p>

---

## Overview

This guide walks you through **Exercise 1** of the **Universal Virtual PLC Trainer**: wire a push button to a PLC input and a pilot light to a PLC output, then press the button to turn on the light.

The trainer runs **locally in a web browser** from a single file on your computer. You do **not** need a physical PLC, CODESYS, an installer, an internet connection, or industrial equipment. The trainer uses its **built-in PLC simulation** for all steps in this guide.

> [!IMPORTANT]
> The trainer is an educational simulation. Its wiring feedback is not a substitute for real-world electrical safety procedures or hardware-specific wiring documentation.

| 1. Open | 2. Wire | 3. Operate |
| :--- | :--- | :--- |
| Launch the 3D workstation and select **Exercise 1**. | Connect the 24 V supply, push button, PLC I/O, and pilot light. | Check your wiring, press the button, and watch the I/O respond. |

> [!NOTE]
> **This is the standalone training route.** External PLC mode is optional and is covered separately in [Connect the trainer to a PLC](how-to_connect-plc.md).

## Before you start

| Requirement | What you need |
| :--- | :--- |
| **Trainer file** | `universal-plc-trainer.html` from the [beta release](../../releases). Select the beta release and download the HTML file from its **Assets** section. No companion files are needed for standalone use. |
| **Web browser** | A current version of Chrome, Edge, Firefox, or Safari. See [Browser compatibility](README.md#browser-compatibility) for testing details. |
| **3D graphics** | A browser and device with **WebGL** available. Hardware acceleration is recommended. |

**Not required:** Administrator rights, CODESYS, physical PLC hardware, a network connection, or a separate installation.

> [!NOTE]
> **The trainer is one self-contained HTML file.** It includes the 3D engine, fonts, and exercises. You can move or rename it without breaking standalone mode, although this may affect access to saved progress. The optional Node.js bridge described in [Connect the trainer to a PLC](how-to_connect-plc.md) is not required for these exercises.

## Open the trainer

Choose either method below. **Option A** is recommended for most students; **Option B** is optional for those using VS Code.

<details open>
<summary><strong>Option A — Open the HTML file directly (recommended)</strong></summary>

1. **Save the trainer.** Open the [Releases page](../../releases), select the beta release, and download `universal-plc-trainer.html` from its **Assets** section. Save it in a folder on your computer, such as `Documents/plc-trainer`.
2. **Launch the workstation.** Double-click the HTML file to open it in your default browser. To use another browser, right-click the file and choose **Open with**.

</details>

<details>
<summary><strong>Option B — Open through VS Code and Live Server</strong></summary>

This method is optional and can be useful if your course already uses VS Code.

1. **Save the file** in a folder on your computer, such as `Documents/plc-trainer`.
2. **Open the folder in VS Code.** Select **File → Open Folder**, then choose the folder containing the trainer.
3. **Install Live Server** if it is not already installed. Open Extensions with `Ctrl+Shift+X` (`Cmd+Shift+X` on macOS), search for **Live Server**, and install it.
4. **Launch the trainer.** Right-click `universal-plc-trainer.html` in VS Code's Explorer and select **Open with Live Server**.

The trainer opens in your browser at a local address similar to `http://127.0.0.1:5500/universal-plc-trainer.html`. Live Server remains active until stopped and can reload the page when the file changes.

> [!TIP]
> You do **not** need VS Code or Live Server to use the trainer. If extension installation is restricted, choose Option A.

</details>

### Once the workstation opens

1. **Confirm the 3D workstation appears.** You should see a power supply, PLC I/O modules, terminal block, push button, and pilot light. If the scene is blank, see [Troubleshooting](#troubleshooting).
2. **Get familiar with the controls.** Use the table below to navigate the workstation.

| Control | How to use it |
| :--- | :--- |
| **Orbit** | Drag with the mouse to rotate your view around the workstation. |
| **Zoom** | Scroll to zoom in or out. **Double-click a terminal** to zoom directly to it. |
| **Pan** | Use the pan controls to reposition the view. |
| **GO TO** | Jump to a station; select the **GO TO** header to collapse the list and make more room. |
| **Learning panel** | Browse exercises and follow the instructions. Drag the panel aside if it covers equipment. |

3. **Use internal simulation.** If you have previously used an external PLC connection, switch back to the built-in PLC simulation before starting this walkthrough.
4. **Select Exercise 1.** Open the exercise library in the learning panel and choose **Exercise 1 — Wire a push button and light**.

All exercises are available from the start; no prior exercise must be completed to unlock another.

> [!TIP]
> Terminal labels can be hard to read at full-bench zoom. **Double-click a terminal before wiring it** to get a closer view.

## Complete your first exercise

**Goal:** Wire a push button to **DI0** and a pilot light to **DO0** so the light turns on while the button is held. Follow the exact terminal-to-terminal connections shown in the trainer's learning panel. The steps here explain **why** each stage matters.

### How the circuit works

```mermaid
flowchart LR
    A["Push button"] -->|Input signal| B["PLC input · DI0"]
    B --> C["Built-in PLC program"]
    C --> D["PLC output · DO0"]
    D --> E["Pilot light"]
```

*This shows the signal flow, not the complete wiring diagram. Supply and return connections are still required.*

### Step-by-step walkthrough

1. **Read the current step.** The learning panel tells you what to connect and why. Use its terminal labels for the exact connections.

2. **Power the panel first.** The bench starts with no wires installed. Connect the supply's **L+** to the **+24 V** terminal and its **M** to the **0 V** terminal. Every exercise starts with the supply rails; check them first whenever something appears unpowered.

3. **Wire the push button to the PLC input.** Click one terminal and then the second to create a wire. To remove a wire, click it.

4. **Wire the PLC output to the pilot light.** Follow the guided connections. The **output module needs its own power connections**, in addition to the signal wire. A correct output signal cannot operate an unpowered module.

5. **Check your wiring.** Press **CHECK WIRING** at any point to review installed wires, missing connections, and connections that do not match the intended circuit.

6. **Test the circuit.** Switch to **Operate** mode, then press and hold the push button. The **pilot light should turn on while the button is held**.

7. **Watch the signals.** Open the **PLC & I/O** tab and press the button again. Follow the sequence: the **DI0** contact closes, the built-in program rung becomes true, and the **DO0** coil energizes.

8. **Try it again.** Select **RESET WIRING** to remove the wires you installed. This **does not affect exercise progress**.

### Understanding CHECK WIRING feedback

| Feedback | What it means | What to do |
| :--- | :--- | :--- |
| **Correct** | The checked connection matches the intended circuit. | Continue to the next guided step. |
| **Try again** | A connection is missing or does not match the intended wiring. | Review the learning panel and adjust your wires. |
| **Safety warning** | The wiring represents a potentially hazardous connection. | Stop and correct that connection before continuing. |

> [!WARNING]
> **A passing signal check is not the same as a complete powered circuit.** If the lamp stays off, check the **+24 V and 0 V supply rails**, the **output module's power connections**, and the **lamp's return to 0 V**.

## Keep exploring

When you finish Exercise 1, you can choose another guided exercise, use Free Practice, or try a diagnostic scenario.

| Mode | What you'll do |
| :--- | :--- |
| **6 guided exercises** | Follow instructions to build and understand industrial I/O circuits, starting with Exercise 1. |
| **Free Practice** | Make your own connections without a prescribed circuit. Use the wiring feedback to explore how connections affect circuit behavior. |
| **9 diagnostic scenarios** | Start with a pre-wired bench, observe the symptoms, and find the hidden fault. |

> [!TIP]
> The trainer's **System** tab provides a glossary, I/O address map, and explanation of the simulation if you encounter unfamiliar terminology.

## Troubleshooting

Expand the category that best matches what you're seeing.

<details>
<summary><strong>Opening the trainer and viewing the workstation</strong></summary>

| Symptom | What to try |
| :--- | :--- |
| **The page opens, but the workstation is blank.** | Check that the downloaded HTML file is complete and reload the page. If WebGL is blocked or unavailable, try another supported browser. An unusually small HTML file may indicate an incomplete download. |
| **The browser says 3D graphics are unavailable.** | WebGL is unavailable or blocked. Try another supported browser. If none works, check your device's graphics capabilities and policy settings. |

</details>

<details>
<summary><strong>Connecting wires and completing guided steps</strong></summary>

| Symptom | What to try |
| :--- | :--- |
| **Wires will not connect.** | Confirm you're in **Wiring** mode, not Operate mode. Click directly on a terminal; double-click it to zoom closer if needed. |
| **A guided step will not complete, but no feedback appears.** | A required connection may be missing, often a supply rail. Press **CHECK WIRING** to see what is missing. |
| **The push button does nothing.** | Switch to **Operate** mode. If already there, check the output module's power and the pilot light's return to **0 V**. |

</details>

<details>
<summary><strong>Progress and resets</strong></summary>

| Symptom | What to know |
| :--- | :--- |
| **Where is my progress kept?** | Progress is stored locally in your browser. To access previously saved progress, reopen the trainer using the same browser, browser profile, and file location or local server address. Moving or renaming the file, switching browsers, clearing browser data, or using private/incognito mode may prevent access to previous progress. Progress from an earlier release may not carry over. |
| **I want to start over.** | **SYSTEM → Clear saved progress**. It asks for a second click to confirm, and it cannot be undone. |
| **RESET WIRING clears the bench.** | This is expected. It removes installed wires **without changing exercise progress**. |

</details>

## Beta testing and feedback

The **Universal Virtual PLC Trainer V1** is available for beta testing. Feedback from faculty and students on the exercises, workstation, and overall learning experience is welcome. Your feedback helps us identify issues and improve the trainer before future releases.

- **[Report a fault or request a feature](https://airtable.com/app4aD7d8dUZWlUT0/pagLJnoYMYpbd6UyK/form)** — Report a specific issue, unexpected behavior, or improvement idea.
- **[Submit an overall review](https://airtable.com/app4aD7d8dUZWlUT0/pageaZrlMt8toMNYm/form)** — Share your experience with usability, learning value, and the trainer as a whole.

For additional assistance, contact [support@weintekusa.com](mailto:support@weintekusa.com). Include the trainer version, your browser, the exercise or diagnostic scenario (if applicable), what you expected to happen, what actually happened, and any relevant screenshots.

## See also

| Resource | Purpose |
| :--- | :--- |
| [Project README](README.md) | Product overview, requirements, support, and feedback. |
| [Connect the trainer to a PLC](how-to_connect-plc.md) | Optional bridge setup, Modbus TCP communication, and CODESYS configuration. |
| [Browser compatibility and system requirements](README.md#browser-compatibility) | Tested browsers, WebGL requirements, and current compatibility limitations. |
| **System tab (inside the trainer)** | Glossary, I/O address map, and simulation behavior. |

---

<p align="center"><sub>Universal Virtual PLC Trainer · Published by <strong>Weintek USA</strong></sub></p>
