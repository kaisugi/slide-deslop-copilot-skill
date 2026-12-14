# slide-deslop

Microsoft 365 Copilot で使うスキルです。PowerPoint スライドの見た目から、AI生成スライドによく見られる特徴（青紫のグラデーション、アイコン代わりの絵文字、飾りの連番、すりガラス風のパネルなど）を探して指摘し、頼めば直し方まで示します。

特徴の一覧は、Web ページの「AIらしさ」を監査するツール [Slophouse](https://github.com/nttcom/slophouse)（NTTドコモビジネス、WISS 2026）の18項目のカタログを、スライド向けに読み替えたものです。

## できること

- **点検**：スライドごとに、どの特徴がどこに当てはまるかを表で返します。
- **修正**：頼むと、指定した項目だけを見た目の範囲で直します。直接編集できない環境では、PowerPoint での操作手順を返します。

本文の言い回しや数値は変えません。会社のテンプレートで決まっている色やレイアウトは、特徴に当てはまっても直さないように指示しています。

## 必要なもの

- Microsoft 365 Copilot（Premium）のライセンス。Copilot Chat（Basic）ではスキルを使えません。
- 組織で Microsoft Purview の情報バリアを使っている場合、Copilot Chat ではスキルを使えません。

詳しくは Microsoft の [Build skills for Microsoft 365 Copilot Chat](https://learn.microsoft.com/plugins/build-copilot-chat-skills) を参照してください。

## 登録のしかた

### Copilot Chat（Teams の Copilot、copilot.cloud.microsoft）

1. このリポジトリの [`slide-deslop/SKILL.md`](slide-deslop/SKILL.md) をダウンロードします。
2. [Copilot Chat](https://copilot.cloud.microsoft/chat) を開き、左側の **エージェント（Agents）** から **その他のエージェント（More agents）** を選びます。
3. **追加（Add）** の横のドロップダウンから **スキルをアップロード（Upload skill）** を選びます。
4. `SKILL.md` をアップロードし、名前と説明を確認して保存します。

登録したスキルは **エージェントとスキル（Agents & Skills）** の画面で確認、オン／オフできます。手順は Microsoft の [Create and edit skills with Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot) に沿っています。画面の表記はバージョンや言語設定によって変わることがあります。

### PowerPoint の Copilot

1. PowerPoint の Copilot ペインで **＋** → **スキルを選択（Choose skills）** → **スキルを管理（Manage skills）** → **スキルを追加（Add skill）** を選びます。
2. `slide-deslop` フォルダごと、または `SKILL.md` をアップロードします。

OneDrive の Skills フォルダに `slide-deslop` フォルダを置く方法もあります。この場合、フォルダ名は `slide-deslop` のままにしてください。`SKILL.md` の `name` と一致しないと読み込まれません。手順は Microsoft の [Use custom skills with Copilot in PowerPoint](https://support.microsoft.com/en-us/PowerPoint/copilot/copilot-in-powerpoint-skills) を参照してください。

### 組織全体に配るとき

部署やチームにまとめて配る場合は、Work IQ Dev Tools（`wiqd`）でプラグインとしてパッケージし、管理者が展開します。個人で使うだけなら上のアップロードで足ります。

## 使い方

スライドのファイルを添付するか、OneDrive や SharePoint 上のファイルを指定して、次のように頼みます。`@slide-deslop` でスキルを明示的に呼び出せます。

```
@slide-deslop このスライドのAIっぽいところをチェックして
```

```
@slide-deslop 点検結果のうち 15 と 12 だけ直して
```

```
@slide-deslop スライド 4〜8 の AI っぽさを、テンプレートは変えずに直して
```

点検結果は次のような形で返ってきます。

| スライド | 特徴 | 該当箇所 | 直し方の案 | 重さ |
| --- | --- | --- | --- | --- |
| 3, 5, 7 | 15. アイコン代わりの絵文字 | 各見出しの先頭 | 絵文字を外す | 中 |
| 1 | 2. 青紫グラデーションの表紙・扉 | 表紙の背景 | 単色かブランドの背景にする | 高 |

項目番号で直す範囲を指定できるので、点検してから必要なものだけ直す使い方を想定しています。

## 点検する18項目

| # | 特徴 | 人間製にも多い |
| --- | --- | --- |
| 1 | 青紫系の配色 | |
| 2 | 青紫グラデーションの表紙・扉 | |
| 3 | ぼやけた大きなグラデーション背景 | |
| 4 | クリーム・ベージュ系の背景色 | ✓ |
| 5 | 暗い背景の上の色付きの光 | |
| 6 | すりガラス風の半透明パネル | |
| 7 | 細い枠線と大きくぼかした影の併用 | |
| 8 | 文字のグラデーション塗り | |
| 9 | 同じ形のカードの等分並び | ✓ |
| 10 | 見出しの上の角丸アイコンタイル | ✓ |
| 11 | 見出しの上の小さなラベル | ✓ |
| 12 | 飾りとしての連番 | ✓ |
| 13 | カードの入れ子 | |
| 14 | カードの一辺だけの太い色線 | ✓ |
| 15 | アイコン代わりの絵文字 | |
| 16 | 基本図形を寄せ集めた絵や、細部の崩れた生成画像 | |
| 17 | 根拠のない飾りバッジ | |
| 18 | 見出しの中の一語だけの斜体 | |

「人間製にも多い」の項目は、Slophouse のカタログで人が作ったページにも広く見られるとされているものです。スキルでは、ほかの特徴と重なっているときだけ強めに指摘します。各項目の見え方と直し方は [`slide-deslop/SKILL.md`](slide-deslop/SKILL.md) に書いてあります。

## Slophouse との違い

- Slophouse は Web ページの DOM と CSS をルールで調べ、一部を画像認識モデルで判定するツールです。このスキルには検出プログラムはなく、Copilot がスライドを見て判断します。そのため、見落としや誤検出は Slophouse より多くなります。
- Web 特有の表現（CSS の `backdrop-filter` や `background-clip: text` など）は、PowerPoint で近い見た目（半透明の図形、文字のグラデーション塗りなど）に置き換えています。
- Slophouse の論文版は検出と可視化だけを行い、修正するかどうかは利用者に任せる設計です。このスキルも、利用者が頼むまでは指摘だけを返します。

## 出典とライセンス

- 特徴のカタログ：[nttcom/slophouse](https://github.com/nttcom/slophouse)（`packages/core/src/model/features.ts`）。Copyright (c) 2026 NTT DOCOMO BUSINESS, Inc. MIT License。
- Slophouse のカタログ自体は、[Impeccable](https://github.com/pbakaus/impeccable)、[Hallmark](https://github.com/Nutlope/hallmark)、[kill-ai-slop](https://github.com/yetone/kill-ai-slop) の3つの OSS をもとにしています。
- このリポジトリも MIT License です（[LICENSE](LICENSE)）。
