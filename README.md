# FlyMerge

ハエの脳（コネクトーム）で Pull Request を判定するジョークツールです。unified diff を小さな刺激語彙へ変換し、実在する FlyBrain 由来のコネクトームを CSR / LIF モデルでシミュレーションして、`approve` / `reject` / `hold` のいずれかを返します。

> **注意**: ソフトウェアの品質や安全性を保証する仕組みではありません。

## クイックスタート

シミュレーションに使う実データは、このリポジトリの `data/connectome.bin.gz` に同梱しています。

```powershell
python flymerge.py --self-test
@'
diff --git a/docs/demo.md b/docs/demo.md
--- a/docs/demo.md
+++ b/docs/demo.md
@@ -1 +1,2 @@
 # Demo
+A harmless documentation example.
'@ | Set-Content demo.diff
python flymerge.py --diff demo.diff --ticks 20 --gain 16 --compare-no-edges --output demo.json --markdown demo.md
```

- `--compare-no-edges` を指定すると、同じ刺激を「実データの接続あり／なし」の条件で再実行し、エッジ経由のシナプス入力回数・入力総量および発火数の差分を JSON に保存します。
- `data/connectome.bin.gz` が存在しない場合は実行を中止します。合成データや乱数データへのフォールバックは行いません。

## 同梱データと出典

実装およびデータの再現元は、[snedea/flybrain](https://github.com/snedea/flybrain) のコミット `9191824d17871b7851645782d53d23f213ddb938` です。同梱している最小バイナリの SHA-256 は次のとおりです。

| ファイル | SHA-256 |
| --- | --- |
| `data/connectome.bin.gz` | `FBF8D440CA1207C7573E1ACDD2366F9D0BEB9B533C1710F21681264F81B1CC49` |

バイナリの実測ヘッダは **139,255 ニューロン／2,698,236 有向エッジ** です。

- **利用条件**: FlyWire 公開データのライセンスは **CC BY-NC 4.0** です。再配布・商用利用については [FlyWire citing guidelines](https://flywire.ai/guidelines) および最新の利用規約に従ってください。
- **主論文**: [Dorkenwald et al., Nature 634, 124–138 (2024)](https://doi.org/10.1038/s41586-024-07558-y)

## GitHub Actions

`.github/workflows/flymerge.yml` は、デフォルトブランチにある信頼済みの実装とデータのみを実行します。

```text
.
├── data/connectome.bin.gz
├── flymerge.py
└── .github/workflows/flymerge.yml
```

### 信頼境界と差分の取得

`pull_request_target` と手動実行（`workflow_dispatch`）のどちらでも、自動判定器を PR 側のコードから実行しない設計にしています。

1. 最初に GitHub API から、対象 PR の `base.sha` / `head.sha` とデフォルトブランチの現在 SHA を取得します。
2. チェックアウトするのはデフォルトブランチの固定 SHA のみで、PR の head ブランチはチェックアウトしません。
3. PR の差分は `GET /repos/{owner}/{repo}/pulls/{number}` に `Accept: application/vnd.github.diff` を付与して取得します。
4. 差分取得の前後でメタデータを再確認し、`base.sha` と `head.sha` が変化していないことを検証します。

### マージの実行条件

`merge` ジョブは、手動実行で対象 PR 番号と `merge=true` を指定し、かつ判定結果が `approve` の場合のみ有効になります。

- 信頼済みの実装をあらためて固定 SHA から実行し、API から取得した差分と `head.sha` を CLI へ渡します。
- CLI 側でも GitHub API から PR のメタデータと差分を再取得し、評価済み差分の SHA-256 および `head.sha` が一致しない場合はマージ API を呼び出しません。
- `hold` / `reject`、head や差分の変更、`merged: false` はすべてマージ失敗またはジョブのスキップとして扱います。
- 認証トークンはコマンドライン引数へ渡さず、`GITHUB_TOKEN` 環境変数のみで受け渡します。

手動実行する際は、まず対象 PR 番号を指定して判定結果を確認したうえで `merge=true` を有効にしてください。

### レポートコメントとレビュー

- 判定結果は、`<!-- flymerge:report:v1 -->` マーカー付きの単一コメントとして PR に投稿します（既存のボットコメントがあれば `PATCH` で更新、なければ `POST` で作成）。
- コメントには判定結果（verdict）、神託、ニューロン数・エッジ数・tick 数、approach / aversive / motor の各チャネル値、エッジ除去比較（ablation）、Actions 実行リンクを記載します。PR 本文や差分の自由記述は埋め込みません。
- PR ごとに Actions の `concurrency` を設定し、`synchronize` イベントが連続した際にコメントが増殖しにくいようにしています。
- 判定が `approve` の場合は GitHub の公式レビュー（`APPROVE`）送信も試みます。リポジトリの Actions 設定で自動レビュー送信が無効な場合は、無理にレビューを作成しようとせず、コメントと判定結果のみを正確に残します（GitHub 公式の REST API および Actions セキュリティ仕様に準拠）。

## 判定とモデル

### 刺激の生成とシミュレーション設定

差分のファイルパスおよび追加・削除行から、テスト・文書・認証／秘密情報・ワークフロー・ランタイム・UI・データなどの語彙を上限付きで抽出し、実在する感覚ニューロン群へ刺激を与えます。

既存の FlyBrain ブラウザ実装の形式・設定に合わせ、以下のパラメータで 20 tick のシミュレーションを行います。

| パラメータ | 値 |
| --- | --- |
| リーク係数（leak） | `0.95` |
| 発火閾値（threshold） | `1.0` |
| 不応期（refractory） | `3` |
| 基準スケール（最大絶対重みで正規化） | `0.15` |
| シミュレーション長 | `20` tick |
| 下流読み出し用シナプスゲイン（`synaptic_gain`） | `16`（無次元） |

※ `synaptic_gain=16` は、同梱の実データで「接続あり／なし」の読み出し差が現れるように調整した運用上の校正値であり、生物学的な測定値ではありません。

### 検証と読み出しのルール

- 入力バイナリは、エッジが送信元インデックス（pre index）順に並んでいることを検証したうえで CSR の行ポインタを構築します。全エッジについて送受信インデックスの範囲と重みの有限性も検証します。
- 判定の読み出しには直接刺激したニューロン群を除外し、実在するエッジを通って到達・発火した下流群のみを使用します。
- 対応するニューロンが欠損している抽象グループは `virtual_groups` として明示し、別のニューロンや乱数で水増ししません。
- 判定は発火した `approach` / `aversive` / `motor` チャネルの比較のみに基づいており、テストの正しさやコードの安全性を証明するものではありません。`reject` であってもコードを自動改変することはなく、`hold` は判断不能を意味します。

## ライセンス

このリポジトリで追加したコードは [MIT License](LICENSE.md) の下で提供されます。コネクトームデータは MIT License の対象外であり、前述の FlyWire **CC BY-NC 4.0** の利用条件および出典表示が優先されます。元のコネクトーム互換形式と実装背景は [snedea/flybrain](https://github.com/snedea/flybrain/tree/9191824d17871b7851645782d53d23f213ddb938) に帰属します。
