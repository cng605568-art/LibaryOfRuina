# nx2android 0.4.0 patches for Library of Ruina on a Mali phone

These are the changes made to the **nx2android 0.4.0** Windows release to get Library of Ruina (Switch, `0100E7A019246000`, update 1.0.3) running on a **Dimensity 6020 phone (Mali-G57 MC2, Android 15)**. Patches 01 to 05 are backports of fixes already on nx2android's `main` after 0.4.0. Patch 06 is an experiment, and 07 only adds debugging tools.

What happens on that phone with all of them: the game boots, the menus and story work, and fights play at 30–40 fps. **Still broken:** after one to three rounds of a fight, the whole picture goes black and stays black (see [`docs/nx2android-mali-report.md`](../../docs/nx2android-mali-report.md)).

| Patch | From nx2android `main` | What it fixes |
|---|---|---|
| `01-mediatek-multi-fd-hardware-buffer.patch` | `5e85d62` (#523) | MediaTek's gralloc hands out three file descriptors per hardware buffer, with metadata first. 0.4.0 mapped `fds[0]`, which failed with `errno=13`, so every memory pool fell back to a copied pool. |
| `02-mali-clean-zero-copy-cache.patch` | `4911e7d` (#551) | Cleans the CPU cache over the zero-copy pages the CPU wrote, before each submission on Mali. |
| `03-audioout-stop-releases-buffers.patch` | `674e5f3` (#471) | On AudioOut `Stop`, hands back every queued buffer and signals the release event, as the Switch does. Without it, FMOD's restart at startup deadlocked: the main thread waited for FMOD's audio-out thread, which was waiting on that event. The game never drew a frame. |
| `04-cpu-decoded-bc-is-guest-compressed.patch` | `ede0917` (#531) | A BC texture decoded on the CPU is still block-compressed in guest memory, so CPU-filled 2D textures in such formats are uploaded. No visible change in Library of Ruina. |
| `05-pool-cache-skips-outer-pools.patch` | `7a6eba1` | `pool_find`'s caches never answer with a pool that has another pool inside it. **Prepared but not yet run on the phone.** |
| `06-mali-zero-copy-uncached-EXPERIMENTAL.patch` | none (idea from `dd5550c`, #685, for PowerVR) | `DM_VK_ZC_UNCACHED=1`: zero-copy hardware buffers are allocated with `CPU_*_RARELY`, which this gralloc maps uncached (the CPU reads them at 1.3–1.7 GB/s against 14–19 GB/s), and patch 02's cleaning is skipped. `=2` keeps the cleaning. The blackout came later but still came. |
| `07-debug-shake-captures.patch` | none | Debugging only. Shaking the phone arms a capture from `env.txt`: `DM_SHAKE_PASSDUMP=1` (pass dump), `DM_SHAKE_PIXEL=WxH:X,Y` (pixel history), `DM_SHAKE_LOGFS=<fs key>` (that shader's texture bindings plus a one-time pass list), `DM_SHAKE_UBO=<shader key>` (uniform-buffer log). Pixel history also accepts RGBA8/BGRA8 targets, such as the window texture. |

## Using them

The patches change only C sources under `nxnative/dm/android` and `nxnative/dm/host`. nx2android compiles those into the app on every port, so they take effect on the next **Port**.

With Git installed, open a Command Prompt in the folder that holds `nxnative` (for example `C:\nx2android`) and apply each patch in order, giving the path to where you saved it:

```
git apply C:\path\to\backports-v0.4.0\01-mediatek-multi-fd-hardware-buffer.patch
```

Each one applies cleanly on top of the ones before it, on an unchanged 0.4.0. If you run nx2android from `main` instead of 0.4.0, you already have 01–05; only 06 and 07 are new there.

## Licence

nx2android and nxnative are MIT-licensed (© 2026 seedds and nx2android's contributors). Patches 01–05 are their code, backported unchanged in substance. Patches 06 and 07 are released under the same MIT licence.
