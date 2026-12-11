# What a Neon VI release contains

No release contains game files, code or assets.

| Part | Files | Owner | License |
| --- | --- | --- | --- |
| Neon VI Launcher | `NeonVILauncher.exe` | Neon VI | Free to use. Source not published. |
| Neon VI layer | `bin\neonvi.exe`, `bin\shader-replace\` | Neon VI, and the larp, VIctory and Darner contributors | GPL-3.0-or-later. The source is `NeonVI-<version>-layer-source.zip` on the same release. |
| NVIDIA DLSS | `bin\dlss\nvngx_dlss.dll`, `bin\dlss\nvngx_dlssg.dll` | NVIDIA Corporation | NVIDIA DLSS SDK license. |
| AMD FidelityFX | `bin\fsr\amd_fidelityfx_*.dll` | Advanced Micro Devices, Inc. | MIT. |
| DirectX 12 Agility SDK | `bin\D3D12\D3D12Core.dll`, `bin\D3D12\d3d12SDKLayers.dll` | Microsoft Corporation | Microsoft DirectX 12 Agility SDK license. |
| ScriptHook VI | `shvi\shvi_core.dll`, `shvi\game\plugins\neonvi_trainer.asi` (with Neon VI's bridge) | The ScriptHook VI contributors, and Neon VI | GPL-3.0-or-later. The source is `NeonVI-<version>-scripthook-source.zip` (ScriptHook VI) and the layer source zip (the bridge, `mods\trainer`) on the same release. |
| GTA VI NativeDB | `shvi\game\natives\1794606036.json` | GTA VI NativeDB from [ScriptHook VI](https://github.com/modpapi/scripthook-vi) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unchanged. |
| SDL 3 | `bin\SDL3.dll` | Sam Lantinga and the SDL contributors | zlib. |
| Velopack | `Update.exe` and the installer | The Velopack contributors | MIT. |
| Open-source Rust libraries | built into `NeonVILauncher.exe` and `bin\neonvi.exe` | Their authors | MIT, Apache-2.0, BSD, ISC, Zlib, MPL-2.0, Unicode-3.0 and others: each library with its licence is in `THIRD-PARTY-LICENSES.txt` beside the launcher. The MPL-2.0 ones (`cssparser`, `selectors`, `dtoa-short`, `option-ext`) are unchanged; their source is on crates.io. |

The layer's own credits, and the links to the projects it builds on, are in the `README.md` inside
the layer source zip.
