# What a Neon VI release contains

No release contains game files, code or assets.

The game runs on the Native engine of **Tequila, by recompdev**. Neon VI is not made or endorsed by
the Tequila team.

| Part | Files | Owner | License |
| --- | --- | --- | --- |
| Neon VI Launcher | `NeonVILauncher.exe` | Neon VI | Free to use. Source not published. |
| Engine: Tequila with Neon VI's additions | `engine\tequila.exe`, `engine\native\tequila-native.exe`, `engine\native\tequila_native.dll`, `engine\bindings.ini` | Tequila (recompdev, Xmarc) and the projects it builds on, and Neon VI | GPL-3.0-or-later (its text is `LICENSE-GPL-3.0.txt` beside the launcher and `engine\LICENSE`). Credits in `engine\ATTRIBUTION.md`. The source is `NeonVI-<version>-engine-source.zip` on the same release. |
| D3D12 Memory Allocator, libdeflate, Opus, RenoDX, faster-startup, VI-Ultrawide | built into the engine | Advanced Micro Devices, Inc. (Memory Allocator), Carlos Lopez Jr. (RenoDX), Zlizz3R (faster-startup), outcome (VI-Ultrawide), and the libdeflate and Opus authors | MIT, and BSD-3-Clause for Opus. Their texts and credits are in `engine\licenses\`. |
| AMD Anti-Lag 2 SDK | built into the engine | Advanced Micro Devices, Inc. | MIT, its text in `engine\ATTRIBUTION.md`. |
| mimalloc | built into the engine | Microsoft Corporation and contributors | MIT, its text in `THIRD-PARTY-LICENSES.txt`. |
| Import from Xbox | `engine\xbox-saves.exe` | Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage), with work by LotteWS, Noamb15, Tequila and Clancy. A modified version, not the official one. | GPL-3.0 with additional terms, in `engine\licenses\Save-Garage-NOTICE.txt`. Its source is in the engine source zip. |
| MFG Unlocker's method (frame generation above 2x on RTX 40) | built into the engine | Michael Robles, [MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker) | MIT, its text in `THIRD-PARTY-LICENSES.txt`. |
| Super Jump and Auto Drive, after Kerosene | built into the engine | ACDevkit and the Kerosene contributors, [Kerosene](https://github.com/ACDevkit/Kerosene) | MIT, its text in `engine\ATTRIBUTION.md`. |
| Unbounded font | built into the engine | The Unbounded Project Authors | SIL Open Font License 1.1, its text in `THIRD-PARTY-LICENSES.txt`. |
| NVIDIA DLSS | `engine\dlss\nvngx_dlss.dll`, `nvngx_dlssd.dll` (Ray Reconstruction), `nvngx_dlssg.dll`, and `engine\streamline\nvngx_dlssg.dll` | NVIDIA Corporation | NVIDIA DLSS SDK license, in `engine\streamline\nvngx_dlss.license.txt`. |
| NVIDIA Streamline and Reflex | `engine\streamline\sl.*.dll` | NVIDIA Corporation | NVIDIA's licenses, their texts in `engine\streamline\`. |
| AMD FidelityFX | `engine\fsr\amd_fidelityfx_*.dll` | Advanced Micro Devices, Inc. | MIT (FidelityFX SDK v2.4.0), its text in `THIRD-PARTY-LICENSES.txt`. |
| Intel XeSS | `engine\xess\libxess.dll`, `libxess_fg.dll`, `libxell.dll` | Intel Corporation | Intel's license, in `engine\xess\LICENSE.txt`. |
| DirectX 12 Agility SDK | `engine\D3D12\D3D12Core.dll`, `engine\native\D3D12\D3D12Core.dll` | Microsoft Corporation | Microsoft DirectX 12 Agility SDK license, unchanged. Its terms are in `THIRD-PARTY-LICENSES.txt` and apply to your use of these files. |
| SDL 3 | `engine\SDL3.dll` | Sam Lantinga and the SDL contributors | zlib. |
| Visual C++ runtime | `msvcp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll` in `engine\` and `engine\native\` | Microsoft Corporation | Microsoft's redistribution terms, in `THIRD-PARTY-LICENSES.txt`. |
| Geist and Geist Mono | built into `NeonVILauncher.exe` | Vercel and The Geist Project Authors | SIL Open Font License 1.1, its text in `THIRD-PARTY-LICENSES.txt`. |
| Velopack | `Update.exe` and the installer | The Velopack contributors | MIT, its text in `THIRD-PARTY-LICENSES.txt`. |
| Open-source Rust libraries | built into `NeonVILauncher.exe` and the engine | Their authors | MIT, Apache-2.0, BSD, ISC, Zlib, MPL-2.0, Unicode-3.0 and others: each library with its license is in `THIRD-PARTY-LICENSES.txt` beside the launcher. The MPL-2.0 ones (`cssparser`, `selectors`, `dtoa-short`, `option-ext`) are unchanged; their source is on crates.io. |

DLSS 5's file (`nvngx_dlssnr.dll`) is not part of any release.
