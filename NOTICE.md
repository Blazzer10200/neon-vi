# What a Neon VI release contains

No release contains game files, code or assets.

| Part | Files | Owner | License |
| --- | --- | --- | --- |
| Neon VI Launcher | `NeonVILauncher.exe` | Neon VI | Free to use. Source not published. |
| Neon VI layer | `bin\neonvi.exe`, `bin\shader-replace\` | Neon VI, and the larp, VIctory and Darner contributors | GPL-3.0-or-later (its text is `LICENSE-GPL-3.0.txt` beside the launcher). The source is `NeonVI-<version>-layer-source.zip` on the same release. Built in: D3D12 Memory Allocator (Advanced Micro Devices, Inc., MIT) and NVIDIA Image Scaling (NVIDIA Corporation, MIT), their texts in `THIRD-PARTY-LICENSES.txt`. |
| Geist and Geist Mono | built into `NeonVILauncher.exe` and `multiplayer\sixm\sixm.dll` | Vercel and The Geist Project Authors | SIL Open Font License 1.1, its text in `THIRD-PARTY-LICENSES.txt` and, for SixM, `multiplayer\sixm\OFL-Geist.txt`. |
| NVIDIA DLSS | `bin\dlss\nvngx_dlss.dll`, `bin\dlss\nvngx_dlssd.dll` (Ray Reconstruction), `bin\dlss\nvngx_dlssg.dll` | NVIDIA Corporation | NVIDIA DLSS SDK license. |
| MFG Unlocker's method (frame generation above 2x on RTX 40) | built into `bin\neonvi.exe` | Michael Robles, [MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker) | MIT, its text in `THIRD-PARTY-LICENSES.txt`. |
| AMD FidelityFX | `bin\fsr\amd_fidelityfx_*.dll` | Advanced Micro Devices, Inc. | MIT (FidelityFX SDK v2.4.0), its text in `THIRD-PARTY-LICENSES.txt`. |
| DirectX 12 Agility SDK | `bin\D3D12\D3D12Core.dll`, `bin\D3D12\d3d12SDKLayers.dll` | Microsoft Corporation | Microsoft DirectX 12 Agility SDK license (package `Microsoft.Direct3D.D3D12` 1.620.2), unchanged. Its terms are in `THIRD-PARTY-LICENSES.txt` and apply to your use of these two files. |
| ScriptHook VI | `shvi\shvi_core.dll`, `shvi\game\plugins\neonvi_trainer.asi` (with Neon VI's bridge) | The ScriptHook VI contributors, and Neon VI | GPL-3.0-or-later. The source is `NeonVI-<version>-scripthook-source.zip` (ScriptHook VI) and the layer source zip (the bridge, `mods\trainer`) on the same release. `shvi_core.dll` has MinHook (BSD-2-Clause) and Dear ImGui (MIT) built in, their texts in `THIRD-PARTY-LICENSES.txt`. The trainer's Add cash row follows Kerosene (MIT), its text in `shvi\NOTICE.txt`. |
| SixM (multiplayer) | `multiplayer\sixm_host.dll`, `multiplayer\sixm\sixm.dll` | Neon VI, from [FasterMP](https://fastermp.app) | GPL-3.0-or-later. The source is `NeonVI-<version>-sixm-source.zip` on the same release. |
| GTA VI NativeDB | `shvi\game\natives\1794606036.json` | GTA VI NativeDB from ScriptHook VI (github.com/modpapi/scripthook-vi, offline since December 2026) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unchanged. |
| SDL 3 | `bin\SDL3.dll` | Sam Lantinga and the SDL contributors | zlib. |
| Visual C++ runtime | `bin\msvcp140.dll`, `bin\vcruntime140.dll`, `bin\vcruntime140_1.dll` | Microsoft Corporation | Microsoft's redistribution terms, in `THIRD-PARTY-LICENSES.txt`. |
| Velopack | `Update.exe` and the installer | The Velopack contributors | MIT, its text in `THIRD-PARTY-LICENSES.txt`. |
| Open-source Rust libraries | built into `NeonVILauncher.exe`, `bin\neonvi.exe` and SixM (`multiplayer\`) | Their authors | MIT, Apache-2.0, BSD, ISC, Zlib, MPL-2.0, Unicode-3.0 and others: each library with its licence is in `THIRD-PARTY-LICENSES.txt` beside the launcher. The MPL-2.0 ones (`cssparser`, `selectors`, `dtoa-short`, `option-ext`) are unchanged; their source is on crates.io. |

DLSS 5's file (`dlss-nr\nvngx_dlssnr.dll`) is not part of any release. The launcher downloads it from
[dlss-unlocked](https://github.com/ShyVortex/dlss-unlocked) only when you press Install, and checks it.

The layer's own credits, and the links to the projects it builds on, are in the `README.md` inside
the layer source zip.
