<div align="center">

# Gamepad Input Tester

**Visualize every axis, trigger and button in real time to kill input lag and fix drift.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Utility-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

Your character walks left when you touch nothing. The menu skips options because a sticky button fires twice. You suspect hardware failure, but the OS says "device ready." Guessing wastes time. Seeing the raw input data ends the debate.

This tool reads the direct HID stream from your controller. It plots stick position, trigger pressure and button states with zero filtering. If the dot moves, your stick is drifting. If the bar fills without touch, your trigger is faulty. Diagnose the gear, don't blame the game.

## 🚀 Quick start

1. Grab the archive from the Download section at the bottom of this page.
2. Extract the folder to your desktop or a USB drive.
3. Plug in your controller, right-click `GamepadTester.exe` and select "Run as administrator".
4. Press any button on your pad; the corresponding highlight on screen confirms the connection.

No compiler. No driver installation. No telemetry.

## 🛡️ Before the first launch

*   **SmartScreen warnings:** Windows flags unsigned executables. Click "More info" then "Run anyway" to bypass the block.
*   **Exclusive mode:** Close Steam, Epic Games Launcher and DS4Windows. These apps hijack the HID stream and may report false inputs or block the tool entirely.
*   **Overlay conflicts:** Disable Discord and MSI Afterburner overlays if the window fails to render at 60 FPS.
*   **Connection order:** Plug the controller in *after* launching the app if it doesn't appear immediately. Some USB hubs require a re-enumeration.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🕹️ **Axis visualization** | Real-time X/Y plot for both sticks with 0-100% range indicators. |
| 📉 **Deadzone detector** | Highlights input values below 5% to identify mechanical drift. |
| 🔘 **Button state map** | Instant color change on press/release with 1ms response tracking. |
| 🎯 **Trigger precision** | Separate L2/R2 bars showing 8-bit or 10-bit resolution depth. |
| 🔄 **Vibration test** | Manual motor control to check left/right rumble intensity independently. |
| 📋 **Profile export** | Save current calibration data to a local JSON file for comparison. |

## ⚙️ Settings that matter

*   **Polling rate display:** Shows the Hz reported by the device. If it drops below 125Hz during gameplay, your USB cable or hub is the bottleneck, not the CPU.
*   **Raw vs Cooked input:** Toggle "Raw Input" to bypass Windows mouse acceleration curves that sometimes bleed into stick emulation.
*   **Stick shape:** Switch between circular and square deadzone views. Circular matches most FPS aim assistants; square matches fighting game movement.

## 🙋 Who it's for

*   **Competitive shooters:** Players who need to confirm if a missed shot was aim error or stick slip.
*   **Retro enthusiasts:** Users adapting old USB pads to modern emulators who need to map axes correctly.
*   **Hardware tinkerers:** People repairing analog sticks who need to verify solder joints hold calibration.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit) |
| **Runtime** | None (statically linked C++) |
| **Rights** | Admin recommended for full HID access |
| **Anti-cheat** | Safe; user-space read-only access |
| **Disk** | < 5 MB extracted |

## 💡 Tips

*   **The center dot isn't perfect:** Most sticks rest at 0.01 or -0.01. Set your in-game deadzone to cover the max resting value shown here, plus 2%.
*   **Trigger Rumble:** Use the vibration test to check for loose wires. If one side buzzes weakly, the internal contact is fraying.
*   **Bluetooth Lag:** If the polling rate fluctuates wildly, switch to a wired connection. Bluetooth interference creates micro-stutters invisible to the eye but fatal to aim.

> Anti-cheat systems monitor for injected DLLs. This tool runs as a standalone process and does not inject code into games. However, always run diagnostics in offline mode or training lobbies to avoid false positives from aggressive anti-tamper engines.

## ❓ FAQ

<details>
<summary>Will this get me banned?</summary>
No. It reads input data only. It does not modify game memory, inject DLLs or automate actions. It is functionally identical to the Windows "Set up USB Game Controllers" panel, just with better graphics.
</details>

<details>
<summary>Why does Defender flag it?</summary>
It is an unsigned executable. Microsoft SmartScreen blocks any .exe without a paid corporate certificate. Add the folder to your exclusions list after verifying the source.
</summary>
</details>

<details>
<summary>Does it need admin rights?</summary>
Not strictly, but admin rights ensure direct HID access. Without them, some wireless dongles may fail to report vibration capabilities or high-frequency polling data.
</details>

<details>
<summary>Does it survive a game update?</summary>
Yes. It interacts with the hardware, not the game client. Game patches do not affect how the OS reports USB inputs.
</details>

<details>
<summary>Can I remap buttons here?</summary>
No. This is a diagnostic tool, not a mapper. Use Steam Input or reWASD for remapping. This tool shows you what the OS currently sees.
</details>

<details>
<summary>Where are configs stored?</summary>
Settings save to `config.json` in the same folder as the executable. Delete it to reset to defaults.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Controller not detected** | Close Steam/Epic. Unplug and replug the USB. Try a different port. |
| **Sticks jump randomly** | Check for dust in the potentiometer. If clean, your hardware is failing. |
| **Buttons stick "on"** | Verify no other macro software (AutoHotKey, Logitech G Hub) is holding the key. |

## 📥 Download

1.  Download the latest ZIP archive from the link below.
2.  Extract all files to a new folder.
3.  Run `GamepadTester.exe`.

👉 **[Get the latest build](https://gamepad.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Sony, Microsoft, Nintendo or Valve.
