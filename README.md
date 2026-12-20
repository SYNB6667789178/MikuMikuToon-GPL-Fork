**中文** ｜ [English](README.en.md) ｜ [日本語](README.ja.md)

> **非官方修改版声明（GPL-3.0 fork）**
>
> 本仓库是 [MikuMikuToon 原项目](https://extensions.blender.org/add-ons/miku-miku-toon/) 的**非官方修改版**，并非原作者 BVan / DEEPSEEK 发布，也不代表原作者的立场或背书。
> **修改日期：2026-12-20**（相对原版的修改内容见本 README 与 git 提交历史）。
> 本修改版已彻底移除原版中的**强制渲染署名水印**、**SHA-256 完整性校验**，以及**校验失败时损毁画面（马赛克、压暗、去饱和）的逻辑**（不是把水印调淡、关闭或绕过）。
> 更严谨的定性：原项目针对程序输出物的强制署名条款超出 GNU GPL v3 第 7(b) 条允许范围，并构成第 7 条末段与第 10 条意义上的“进一步限制”（further restriction）；依据这两条，接收者有权将其移除。完整依据、官方 FAQ 链接与声明原文见下文 [GPL 合规声明](#gpl-compliance)。
>
> 原项目来源（仅供追溯，不是本修改版的获取渠道）：https://extensions.blender.org/add-ons/miku-miku-toon/
> 本修改版**只通过本 GitHub 仓库获取和分发**；Blender 扩展官网与原项目页面不提供本修改版。

# MikuMikuToon（非官方修改版）

**给 MMD 模型用的 Blender 卡渲（卡通渲染）插件修改版。**

把 `.pmx` / `.pmd` 模型导进 Blender，点一下按钮，它就变成 MMD 那种干净利落的平涂质感 ——
不是"再叠一层滤镜"，而是**从模型自己的材质数据重新搭一套卡渲**。

---

## 安装

### 需要什么

* **Blender 4.3 或更新版本**（扩展包需要 Blender 4.2+ 的扩展系统；本插件用到 4.3 才有的接口）
* 开源插件 **[mmd_tools](https://extensions.blender.org/add-ons/mmd-tools/)** —— 导入 MMD 模型要靠它

### 装插件

1. **只从本 GitHub 仓库获取本修改版**：从本仓库 [Releases](../../releases) 页面下载 `MikuMikuToon-GPL-Fork-1.10.1.zip`（zip 根目录已含 `blender_manifest.toml`，是 Blender 4.2+ 扩展包，不需解压后再压）；或下载/克隆本仓库源码后按扩展格式自行打包（本修改版不在 Blender 扩展官网或原项目页面发布）
2. 打开 Blender：`编辑 > 偏好设置 > 扩展`（Blender 4.2+ 的扩展系统）
3. 右上角的下拉箭头 `v` → **从磁盘安装**
4. 选那个 zip → 在扩展列表中启用 **MikuMikuToon (Unofficial Modified Version)**（扩展 id：`mikumikutoon_gpl_fork`）
5. **重启 Blender**

> **为什么要重启**：正在运行的 Blender 不会重新加载插件代码。不重启的话，
> 新装的版本可能不生效，或者面板干脆不出现。

### 装 mmd_tools

如果你还没装：

`编辑 > 偏好设置 > 扩展` → 搜 `mmd_tools` → 安装并启用

### 确认装好了

按 `N` 打开侧栏，页签栏里有一个 **Toon**。点开就是插件面板。

**万一没看到面板**：
1. 在偏好设置里把「MikuMikuToon (Unofficial Modified Version)」**取消勾选再重新勾上**
2. 还不行就重启 Blender
3. 看系统控制台里 `[MikuMikuToon]` 开头的行 —— 插件会自己把「缺了什么、怎么办」打出来
4. 也可以在 Python 控制台敲 `bpy.ops.mikumikutoon.selfcheck()`，它会打一份完整自检报告

## 怎么用

1. 用 mmd_tools 把模型导入 Blender
2. 选中模型（物体模式。也可以切到「替换单个【材质】」只处理选中的材质）
3. `N` → **Toon** 标签 → 点 **一键卡渲**
4. 想调就调：「其它设置」里的描边粗细 / 颜色 / 目影，泛光区块里的添加泛光与游戏预设

出图前建议把**色彩管理**的视图变换保持「标准」—— 一键卡渲会自动帮你切过去，
因为 AgX / Filmic 会把卡渲的颜色洗淡、明暗压平。

## 许可与素材

* 本修改版同样以 **GNU GPL v3** 发布，仓库根的 [`LICENSE`](LICENSE) 全文保持原样未修改。
  原项目版权归原作者 BVan / DEEPSEEK 所有；六个源文件顶部均含 `© 2025 BVan / DEEPSEEK`
  版权声明（其中 `mmt_compat.py` 原缺独立版权行，已补上，未改动其兼容逻辑）。
* 本修改版是依据 **GNU GPL v3 第 7 条末段与第 10 条**，对原项目附加条款进行的合规移除：
  原版强制渲染署名水印、SHA-256 完整性校验及校验失败损毁画面的逻辑已全部删除，
  不是把水印调淡、关闭或绕过，而是彻底移除该进一步限制。原项目附加的输出署名要求
  不属于 GPL v3 第 7(b) 条允许的“保留材料中或作品所显示法律声明中的作者署名”，
  超出第 7(b) 条允许范围，并构成第 10 条意义上的进一步限制（further restriction）。
* 相关官方参考：
  [GPL v3 第 7 条](https://www.gnu.org/licenses/gpl-3.0.html#section7) ·
  [GPL v3 第 10 条](https://www.gnu.org/licenses/gpl-3.0.html#section10) ·
  [GNU GPL FAQ: Is there some way that I can GPL the output people get from use of my program?](https://www.gnu.org/licenses/gpl-faq.html#GPLOutput) ·
  [GNU GPL FAQ: In what cases is the output of a GPL program covered by the GPL too?](https://www.gnu.org/licenses/gpl-faq.html#WhatCaseIsOutputGPL) ·
  [GNU GPL FAQ 总目录](https://www.gnu.org/licenses/gpl-faq.html) ·
  [Blender 官方许可说明](https://www.blender.org/about/license/)。
* 原节点资产 `MikuMikuToonData/MikuMikuToonShading.blend` 未修改：其中内部节点组名
  `BVToon_Shading` 只是着色节点组名称，不是强制署名/水印逻辑。本修改版仅移除运行时强制水印、
  SHA-256 完整性校验及校验失败损毁画面的逻辑，未改动 `.blend` 二进制。
* 发行包是 Blender 4.2+ 扩展格式，zip 根目录直接包含 `blender_manifest.toml` 与 `__init__.py`：
  扩展 id 为 `mikumikutoon_gpl_fork`，显示名为 `MikuMikuToon (Unofficial Modified Version)`，
  最低 Blender 4.3，SPDX 许可标识为 `GPL-3.0-or-later`（与原项目扩展页面的许可一致），
  并声明 `files` 权限用于读取模型贴图与随附的着色资产。
  若要用官方 `blender --command extension build` 从源码目录构建，需先将 `MikuMikuToon`
  目录重命名为与 id 一致的 `mikumikutoon_gpl_fork`；Release 里的 zip 已按扩展格式打包好。
* 本修改版**不是**原作者发布，也未获得原作者背书；插件名称与面板中的“非官方修改版
  / Unofficial Modified Version”标识仅用于避免与原作者版本混淆。
* 插件**不含**任何 MMD 模型、贴图、动作或表情数据。用自制或合法取得的素材出图、
  对外发布时，请遵守**素材各自作者的使用规范** —— 这一条比插件本身的许可更重要，
  详见 [`MMD-NOTICE.md`](../MMD-NOTICE.md)。

<a id="gpl-compliance"></a>
## GPL 合规声明

注：下方声明原文保持原样，其中“违反 GPL v3 第 7 条 / 第 10 条”的标题为原文措辞；本仓库采用的更严谨定性见上方“许可与素材”：原附加条款超出 GPL v3 第 7(b) 条允许范围，构成第 10 条意义上的 further restriction。依据第 7 条末段与第 10 条，接收者有权移除该条款。

违反 GPL v3 第 7 条：附加条款越界
GPL v3 第 7 条只允许版权持有人添加特定类型的附加条款，其中与署名相关的是 7(b)：要求保留“材料中”或“包含该材料的作品所显示的适当法律声明中的”作者署名。

GNU 官方 FAQ 对此说得很死：GPLv3 只允许第 7 条列出的那几种限制，其他任何非许可性附加条款都算“进一步限制”。版权持有人当然可以加任何要求，但加了之后，本质上就是在用另一套许可证发布软件，不再是 GPL。

BVan 要求“用本插件制作的作品（图片、视频等）对外发布时须注明：渲染 BVToon / @BVan”。这管的是程序输出物，不是插件源码本身。GPL 第 7(b) 管不到输出物，所以这条属于第 7 条之外的“进一步限制”。

违反 GPL v3 第 10 条：对下游施加进一步限制
GPL v3 第 10 条明确规定：“你不得对行使本许可证授予或确认的权利施加任何进一步限制”。

第 7 条末段也写得很清楚：所有其他非许可性附加条款都被视为第 10 条所说的“进一步限制”。如果收到的程序包含这种进一步限制，接收者有权移除该条款。

BVan 的输出署名要求，加上 mmt_integrity.py（SHA-256 校验）和 mmt_damage.py（校验失败就马赛克、压暗、去饱和），等于用技术手段强制用户遵守一个 GPL 不允许的附加条件。这不是“署名保护”，是对用户行使 GPL 权利（自由使用、自由输出作品）的惩罚性限制。

和 Blender 官方立场直接冲突
Blender 官方 FAQ 明确：你用 Blender 创作的作品（图片、视频、.blend 文件）完全是你自己的财产，可以按任何条件授权或出售。Blender 的 GPL 管的是软件本身的分发和修改，不管你的输出物。

BVan 的插件跑在 Blender 生态里，却试图对输出物强制署名，并用损毁画面来惩罚不署名的人，这和 Blender 官方对 GPL 输出物的解释是反着来的。
