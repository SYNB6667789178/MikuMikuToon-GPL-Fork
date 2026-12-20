[中文](README.md) ｜ [English](README.en.md) ｜ **日本語**

> **非公式改変版（GPL-3.0 フォーク）**
>
> このリポジトリは [MikuMikuToon 原プロジェクト](https://extensions.blender.org/add-ons/miku-miku-toon/) の**非公式改変版**であり、原作者 BVan / DEEPSEEK による公開・承認ではありません。
> **改変日: 2026-12-20**（原版からの変更は本 README と git 履歴に記載）。
> 強制レンダリング署名透かし、SHA-256 完全性チェック、および検証失敗時に画面を破損させる処理（モザイク・暗転・彩度低下）を完全に削除しました（透かしを薄くする・無効化する・回避するのではなく、削除しています）。
> より正確には、原プロジェクトの出力署名要件は GPL v3 第 7(b) 条が許容する範囲を超えており、第 7 条末段および第 10 条にいう「さらなる制限（further restriction）」に該当します。受領者はこれらの条項に基づき当該制限を削除できます。完全な根拠と公式 FAQ へのリンクは [README.md](README.md#gpl-compliance) の GPL 準拠声明を参照してください。
>
> 原プロジェクトの公開ページ（来歴確認用。本改変版の配布元ではありません）：https://extensions.blender.org/add-ons/miku-miku-toon/
> 本改変版は**この GitHub リポジトリからのみ**配布されます。

# MikuMikuToon（非公式改変版）

**MMD モデルを Blender でトゥーン（セルルック）にするアドオンの改変版。**

`.pmx` / `.pmd` モデルを Blender に読み込み、ボタンをひとつ押すだけで MMD らしい
すっきりしたフラットな質感になります —— フィルターを重ねるのではなく、
**モデル自身のマテリアルデータからトゥーン構成を組み直します**。

---

## インストール

### 必要なもの

* **Blender 4.3 以降**（拡張機能パッケージには Blender 4.2 以降の拡張システムが必要。本アドオンは 4.3 で追加された API を使用）
* オープンソースのアドオン **[mmd_tools](https://extensions.blender.org/add-ons/mmd-tools/)** —— MMD モデルの読み込みに必要です

### アドオンのインストール

1. 本改変版は**この GitHub リポジトリからのみ**入手してください：このリポジトリの [Releases](../../releases) から `MikuMikuToon-GPL-Fork-1.10.1.zip` をダウンロードします（zip ルートに `blender_manifest.toml` を含む Blender 4.2+ 拡張機能パッケージです。展開して圧縮し直す必要はありません）。またはリポジトリをダウンロード/クローンし、拡張機能のレイアウトで自分でパッケージ化します。Blender 拡張機能サイトや原プロジェクトのページでは本改変版を配布していません
2. Blender で：`編集 > プリファレンス > 拡張機能`
3. 右上のドロップダウン矢印 `v` → **ディスクからインストール**
4. zip を選択 → 拡張機能一覧で **MikuMikuToon (Unofficial Modified Version)** を有効化（拡張機能 id: `mikumikutoon_gpl_fork`）
5. **Blender を再起動**

> **なぜ再起動が必要か**：起動中の Blender はアドオンのコードを再読み込みしません。
> 再起動しないと、新しく入れた版が反映されなかったり、パネルがそもそも出なかったりします。

### mmd_tools のインストール

まだ入っていない場合：

`編集 > プリファレンス > 拡張機能` → `mmd_tools` を検索 → インストールして有効化

### 入ったかどうかの確認

`N` でサイドバーを開くと、タブに **Toon** があります。開けばアドオンのパネルです。

**パネルが見当たらない場合：**
1. プリファレンスで「MikuMikuToon (Unofficial Modified Version)」の**チェックを外して、もう一度入れる**
2. それでも駄目なら Blender を再起動
3. システムコンソールの `[MikuMikuToon]` で始まる行を見てください ——
   何が足りないか、どうすればよいかをアドオン自身が出力します
4. Python コンソールで `bpy.ops.mikumikutoon.selfcheck()` を実行すると、完全なレポートが出ます

## 使い方

1. mmd_tools でモデルをインポート
2. モデルを選択（オブジェクトモード。選択したマテリアルだけを処理する
   「単一マテリアルを置換」に切り替えることもできます）
3. `N` → **Toon** タブ → **ワンクリック・トゥーン** を押す
4. 好みで調整：「その他の設定」の輪郭線の太さ / 色 / 目影、グローのブロックには
   グローの追加とゲーム別プリセットがあります

レンダリング前に**カラーマネジメント**のビュートランスフォームは「Standard」のままに
してください —— ワンクリック・トゥーンが自動で切り替えます。
AgX / Filmic はトゥーンの色を洗い流し、明暗を平坦にしてしまうためです。

## ライセンスと素材

* 本改変版は **GNU GPL v3** で公開されています。リポジトリ直下の [`LICENSE`](LICENSE) は
  原文のまま保持し、すべてのソースファイルに原プロジェクトの著作権表示
  `© 2025 BVan / DEEPSEEK` を記載しています（独立した著作権行がなかった
  `mmt_compat.py` には追記しましたが、互換ロジックは変更していません）。
* 本フォークは、原プロジェクトの強制出力署名透かし、SHA-256 完全性チェック、検証失敗時の画面破損処理を
  **GPL v3 第 7 条末段および第 10 条**に基づいて削除したものです。原プロジェクトの出力署名要件は
  7(b) が許容する範囲を超え、第 10 条にいうさらなる制限（further restriction）に該当します。
  本フォークはこの制限を弱めたり無効化・回避したりせず、完全に削除しています。
* 公式参考：[GPL v3 第 7 条](https://www.gnu.org/licenses/gpl-3.0.html#section7) ·
  [GPL v3 第 10 条](https://www.gnu.org/licenses/gpl-3.0.html#section10) ·
  [GNU GPL FAQ: Is there some way that I can GPL the output people get from use of my program?](https://www.gnu.org/licenses/gpl-faq.html#GPLOutput) ·
  [GNU GPL FAQ: In what cases is the output of a GPL program covered by the GPL too?](https://www.gnu.org/licenses/gpl-faq.html#WhatCaseIsOutputGPL) ·
  [GNU GPL FAQ 一覧](https://www.gnu.org/licenses/gpl-faq.html) ·
  [Blender ライセンス情報](https://www.blender.org/about/license/)。
* 同梱の `MikuMikuToonData/MikuMikuToonShading.blend` は未変更です。内部のノードグループ名
  `BVToon_Shading` はシェーディング用ノードグループ名にすぎず、強制署名・透かし処理ではありません。
  本改変版は実行時の強制透かし、SHA-256 完全性チェック、検証失敗時の画面破損処理のみを削除しており、
  `.blend` バイナリは変更していません。
* 配布 zip は Blender 4.2+ 拡張機能パッケージで、zip ルートに `blender_manifest.toml` と
  `__init__.py` を直接含みます。拡張機能 id は `mikumikutoon_gpl_fork`、表示名は
  `MikuMikuToon (Unofficial Modified Version)`、最低 Blender 4.3、SPDX ライセンス識別子は
  `GPL-3.0-or-later`（原プロジェクトの拡張機能ページのライセンスと一致）、モデルのテクスチャと
  同梱のシェーディングアセットを読むための `files` 権限を宣言しています。
  公式の `blender --command extension build` をソースディレクトリから使う場合は、
  ディレクトリ名を id に合わせて `MikuMikuToon` から `mikumikutoon_gpl_fork` に変更してください。
  Release の zip は拡張形式で正しくパッケージ済みです。
* 本改変版は原作者による公開・承認ではありません。「Unofficial Modified Version」という表示は
  原版との混同を防ぐためのものです。
* 本アドオンは MMD のモデル・テクスチャ・モーション・表情データを**一切含みません**。
  自作または適法に入手した素材で制作し公開する場合は、**素材それぞれの作者の利用規約**に
  従ってください —— これはアドオン自体のライセンスより重要です。詳しくは
  [`MMD-NOTICE.md`](../MMD-NOTICE.md) をご覧ください。
