# 歌詞演出（`lyric-direction`）

[简体中文](README.md) · [English](README.en.md) · **日本語**

**観客が最初にどこを見るか、この一文をどう読み切るか、最後に何が残るかを決める。** リリックビデオ、MV、PV、キネティックタイポグラフィ、タイトル演出のための**純粋な審美ディレクション特化 Agent Skill** です。

[v1.0.0 パッケージをダウンロード](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/lyric-direction-1.0.0.zip) · [SHA-256 検証マニフェスト](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/release-manifest.json) · [制作系姉妹スキル `wabun-motion`](https://github.com/NiniTakukon/wabun-motion)

日本語・中国語および英日中の混植に対応。外部ランタイム依存ゼロで、簡潔な演出指針ドキュメントと 4 枚のオリジナル図版だけで構成されています。

---

## できること / やらないこと

- **できること**
  - **構図と余白設計**：人物の視線、仕草、光点、前後カットの動きに合わせて文字群を配置し、大小の階層、仮名の収め方、縦横組み、高コントラスト明朝と英語サビの混植バランスを判断します。
  - **動きの主従とリズム**：アクセントを「出現・到達・急停止・消失」のどこに落とすかを決め、緩急の差、カメラワークとの役割分担、繰り返しサビの変化や引き際の作り方を組み立てます。
  - **審美レビューと改稿提案**：第一印象から最も見栄えを左右する一点を具体的に指摘し、残すべき良い関係と、修正によって何を失うか（トレードオフ）を明示します。
- **やらないこと**
  - 視覚的な判断と演出構想のみを担当し、筆画分解、コード／スクリプト生成、ソフト固有の数値パラメータ出力、レンダリング、技術検査は**一切行いません**。
  - 単体で完結して動作します。[和文モーション（`wabun-motion`）](https://github.com/NiniTakukon/wabun-motion) などの制作スキルと併用する場合も、「見せたい効果・残したい字形・空けておく余白」を伝えるだけに留め、他スキルの導入を前提としません。

---

## 4 枚のオリジナル視覚図版

構図・階層・反復・余韻の 4 テーマを、対照レイアウトと連続絵コンテで解説するオリジナル図版です（以下は日本語解説版。画像を読めないテキスト環境でも、リファレンス本文だけで判断できるよう設計しています）。

### A · 文字と視線（構図と余白）
![図版 A · 二つの文字群のあいだに視線を残す](docs/plates/ja/a-gaze.png)

### B · 大文字と通読ライン（階層と一本の読み筋）
![図版 B · 一文を読み切る道筋を一つに絞る](docs/plates/ja/b-reading.png)

### C · 反復と取り下げ（占有面積の積み上げと収縮）
![図版 C · 二度目の呼びかけはどこへ置くか](docs/plates/ja/c-echo.png)

### D · 長い横画と仮名（骨格の固定と余韻の延伸）
![図版 D · 字形を定めてから、余韻を一画に託す](docs/plates/ja/d-aftertone.png)

---

## インストール方法

### 方法 1：CLI からワンコマンド導入

```bash
npx skills add NiniTakukon/lyric-direction
```

### 方法 2：Release の ZIP を手動配置

[Releases](https://github.com/NiniTakukon/lyric-direction/releases/latest) から `lyric-direction-1.0.0.zip` をダウンロードして展開し、中の `lyric-direction/` フォルダを各クライアントの Skills ディレクトリへ配置するだけで自動認識されます（ビルド・依存導入不要）：

| クライアント | 推奨ユーザーパス | プロジェクトパス |
|---|---|---|
| **Antigravity** | `~/.gemini/config/skills/lyric-direction` | `<project>/.agents/skills/lyric-direction` |
| **Codex / Copilot / Windsurf / OpenCode** | `~/.agents/skills/lyric-direction` | `<project>/.agents/skills/lyric-direction` |
| **Claude Code** | `~/.claude/skills/lyric-direction` | `<project>/.claude/skills/lyric-direction` |
| **Cursor** | `~/.cursor/skills/lyric-direction` | `<project>/.cursor/skills/lyric-direction` |
| **Gemini CLI** | `~/.gemini/skills/lyric-direction` | `<project>/.gemini/skills/lyric-direction` |

> GitHub が自動生成する「Source code」アーカイブはリポジトリ全体を含みます。手動導入には Releases の `lyric-direction-1.0.0.zip`、または本リポジトリ内の `skills/lyric-direction/` フォルダをご利用ください。

---

## パッケージ構成

```text
skills/lyric-direction/
├── SKILL.md                   # メイン指針と課題別ルーティング
├── README.md                  # スキル同梱ガイド
├── LICENSE                    # MIT ライセンス
├── agents/
│   └── openai.yaml            # Codex 等クライアント向け UI メタデータ
└── references/
    ├── composition.md         # 余白・字形・大小階層・多言語混植
    ├── motion.md              # 動きの組み立て・間・サビ展開
    ├── studies.md             # 4 本の MV 観察ケースと図版索引
    ├── critique.md            # 審美レビュー・改稿事例・逆検証
    └── plates/                # オリジナル参考図版 4 枚（1600×1120 RGB PNG）
```

## ライセンス

すべてのドキュメントおよびオリジナル図版は [MIT License](LICENSE) のもとで公開されています。
