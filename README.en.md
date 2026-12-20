[中文](README.md) ｜ **English** ｜ [日本語](README.ja.md)

> **Unofficial modified version (GPL-3.0 compliance fork)**
>
> This repository is an **unofficial modified version** of [MikuMikuToon](https://extensions.blender.org/add-ons/miku-miku-toon/). It is not published by or endorsed by the original author (BVan / DEEPSEEK).
> It completely removes the forced render credit watermark, the SHA-256 integrity check, and the render-damage logic (mosaic, darkening, desaturation) triggered when verification fails — it does not merely lower, disable, or bypass the watermark.
> Under GPL v3 §7 (final paragraph) and §10, those restrictions on program output and downstream users are further restrictions that GPL does not permit; recipients may remove them. See the full compliance statement in [README.md](README.md#gpl-compliance).
>
> Original project page (for provenance only; it does not distribute this modified version): https://extensions.blender.org/add-ons/miku-miku-toon/
> This modified version is distributed **only through this GitHub repository**.

# MikuMikuToon (Unofficial GPL-3.0 Compliance Fork)

**Toon shading for MMD models, in Blender — modified GPL compliance fork.**

Import a `.pmx` / `.pmd` model into Blender, press one button, and it turns into the clean
flat-shaded look MMD has — not by stacking a filter on top, but by **rebuilding a toon setup
from the model's own material data**.

---

## Installation

### Requirements

* **Blender 3.6 or newer** 
* The open-source add-on **[mmd_tools](https://extensions.blender.org/add-ons/mmd-tools/)** — importing MMD models relies on it

### Install the add-on

1. Get this modified version **only from this GitHub repository**: download `MikuMikuToon-GPL-Fork-1.10.1.zip` from this repository's [Releases](../../releases) page, or download/clone this repository and zip it yourself. It is not distributed through Blender Extensions or the original project page
2. In Blender: `Edit > Preferences > Add-ons`
3. The dropdown arrow `v` in the top right → **Install from Disk**
4. Pick the zip → tick the checkbox next to **MikuMikuToon**
5. **Restart Blender**

> **Why restart?** A running Blender does not reload add-on code. Without a restart the newly
> installed version may not take effect, or the panel may simply not appear.

### Install mmd_tools

If you don't have it yet:

`Edit > Preferences > Get Extensions` → search for `mmd_tools` → install and enable

### Check that it worked

Press `N` to open the sidebar — there is a **Toon** tab. Open it and you have the panel.

**If the panel doesn't show up:**
1. In Preferences, **untick "MikuMikuToon" and tick it again**
2. If that doesn't help, restart Blender
3. Read the lines starting with `[MikuMikuToon]` in the system console — the add-on prints
   what is missing and what to do about it
4. You can also run `bpy.ops.mikumikutoon.selfcheck()` in the Python console for a full report

## How to use it

1. Import the model with mmd_tools
2. Select the model (object mode; you can also switch to "replace a single material" to
   process only the selected material)
3. `N` → the **Toon** tab → press **One-click toon**
4. Tweak whatever you like: outline thickness / colour / eye shadow under "other settings",
   and the glow section holds "add glow" plus per-game presets

Before rendering, leave the **colour management** view transform on "Standard" — one-click toon
switches it for you, because AgX / Filmic washes out the toon colours and flattens the shading.

## Licence and assets

* This modified version is released under **GNU GPL v3**. The full licence text is kept in
  [`LICENSE`](LICENSE) at the repository root, and the original copyright notices
  (`© 2025 BVan / DEEPSEEK`) remain in the source files.
* This fork removes the original project's forced output-credit watermark, SHA-256 integrity check
  and verification-failure render-damage logic as permitted by **GPL v3 §7 (final paragraph) and
  §10**. The original output-credit requirement was not a permitted 7(b) notice-preservation term;
  it was a further restriction on program output. This fork removes that restriction entirely
  rather than weakening, disabling or bypassing it.
* Official references: [GPL v3 §7](https://www.gnu.org/licenses/gpl-3.0.html#section7) ·
  [GPL v3 §10](https://www.gnu.org/licenses/gpl-3.0.html#section10) ·
  [GNU GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html) ·
  [Blender licence information](https://www.blender.org/about/license/).
* This modified version is **not** published or endorsed by the original author; the
  "GPL-3.0 Compliance Fork" label is used only to distinguish it from the original.
* The add-on contains **no** MMD models, textures, motions or expression data. When you publish
  renders made with your own or legally obtained assets, please follow **each asset author's own
  terms of use** — that matters more than this add-on's licence. See
  [`MMD-NOTICE.md`](../MMD-NOTICE.md).
