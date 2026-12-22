# keifu

戸籍情報をもとにした家系図を手入力で登録・管理し、一般公開するウェブアプリ。
和風のビジュアル（縦書きの人名・和紙風の地色・明朝体）で描画することが特徴。
養子縁組・再婚・片親のみ判明、に対応する。人数は〜50人規模。

Cloudflare Workers + Static Assets + D1 で運用するが、
**Phase 5 に入るまで Cloudflare アカウントは不要。全てローカルで完結させる。**

## ドキュメントの地図

**設計ドキュメントが正で、コードが従う。** 実装を書く前に該当するものを読む。

| 知りたいこと | 見る場所 |
|---|---|
| 何をどの順で作るか、今どこまで進んだか | [docs/plan.md](docs/plan.md) |
| DB スキーマ、バリデーション、続柄の導出 | [docs/design/data-model.md](docs/design/data-model.md) |
| 世代割当、横位置計算、結線、テスト観点 | [docs/design/layout-engine.md](docs/design/layout-engine.md) |
| デザイントークン、層構成、縦書きの実装 | [docs/design/design-system.md](docs/design/design-system.md) |
| 識別子の綴り、日本語との対応 | [docs/design/glossary.md](docs/design/glossary.md) |
| なぜこの設計になっているか | [docs/adr/](docs/adr/README.md) |

`docs/archive/` は初版の計画。レビュー前の内容なので参照しない。

## スキル

**全て引数なしで動く。** 何をすべきかはリポジトリの状態から決まる。
`/implement`・`/adr`・`/ship` だけがこのリポジトリのもの。それ以外は `/simplify` を除き
[yamat47/github-toolkit](https://github.com/yamat47/github-toolkit) から入れたもので、ここでは編集しない。
更新は `.github/workflows/update-skills.yml` が毎月 PR にする。

| コマンド | 引数なしのときの挙動 |
|---|---|
| `/implement` | ブランチ・未コミットの変更・テストの赤緑・`docs/plan.md` から現在地を割り出して再開する |
| `/simplify` | 現在の差分を見直す |
| `/create-pr` | 見直しとチェックを通し、変更を意味のある単位でコミットして、ドラフトの PR を作る。コミットだけを頼むこともできる |
| `/adr` | 直近の変更から記録すべき判断の候補を挙げる |
| `/ship` | 上記を順に呼び、CI が緑ならマージして main を最新にする。1回で1タスク |

実装からコミットまでの流れは決まっている。**順番を飛ばさない。**

```
Red → Green → Refactor → test/lint/typecheck → /simplify → 動作確認 → コミット
```

マージまで一気に進めるなら `/ship`。上の流れを飛ばすためのものではなく、
その先の `/create-pr` → CI 待ち → マージ → ローカル整理 を続けて回すためのもの。

### コンテキストを消してから再開する前提で書く

`/implement` は会話の履歴に頼らない。中断するときは、次のどちらかにしておく。

- **コミット済み** — `docs/plan.md` のチェックまで終わっている
- **未コミットだが状態が読める** — 書きかけの Red が1本だけある、など

複数のタスクの変更が未コミットで混ざった状態にしない。再開時にどこから
続ければよいか判断できなくなる。

## 進め方の原則

このプロジェクトは t-wada の流儀に従う。

> コードには How、テストコードには What、コミットログには Why、コードコメントには Why not を書こう
> — [Takuto Wada](https://x.com/t_wada/status/904916106153828352)

- **テスト駆動開発で進める。** Red → 失敗の確認 → Green → Refactor。
  `src/domain/**` と `worker/**` は例外なく TDD → [.claude/rules/tdd.md](.claude/rules/tdd.md)
- **整えてからコミットする。** 緑になった直後のコードをそのままコミットしない。
  `/simplify` を通し、反映したものだけを積む。「後で綺麗にする」は来ない
- **動かしていないものを「できた」と言わない。** テストが緑なのと動くのは別。
  コミット前に手で動かし、確認した内容を PR に書く。見た目はその場で目で見て確かめる
- **コミットログには Why を書く。** What と How は diff にある。
  Conventional Commits の prefix（`feat:` など）は付けない
- **コードコメントには Why not を書く。** コードを読めば分かることは書かない
  → [.claude/rules/code-comments.md](.claude/rules/code-comments.md)
- **層の境界を守る。** lint が層境界で落ちたら設計が間違っているシグナル。
  `eslint-disable` で回避しない → [.claude/rules/layer-boundaries.md](.claude/rules/layer-boundaries.md)
- **設計ドキュメントと違う実装をしそうになったら止まる。**
  先にドキュメントを直してから実装する。両者は別のコミットにする

## 言語

- ドキュメント、コミットログ、コードコメント、テスト名は**日本語**
- 識別子は英語。綴りは [docs/design/glossary.md](docs/design/glossary.md) に揃える

日本語で書く理由は、家系図のドメイン用語（続柄・養子縁組・家族ユニット）を
英語に訳すと意味が失われるため。

## コマンド

```bash
pnpm dev                                             # Vite + workerd + D1(ローカル) + HMR
pnpm test                                            # Vitest
pnpm lint                                            # ESLint（層境界ルールを含む）
pnpm typecheck                                       # tsc --noEmit
pnpm storybook                                       # コンポーネントカタログ
pnpm exec wrangler d1 migrations apply keifu --local # マイグレーション適用
```

パッケージマネージャは **pnpm**。Node のバージョンは `.nvmrc` が正で、CI も同じものを読む。

上の4つは PR ごとに GitHub Actions が回す（`.github/workflows/ci.yml`）。
`test` / `lint` / `typecheck` が独立したチェックとして付く。

## 注意

- `@cloudflare/vite-plugin` と `wrangler.jsonc` の設定キーは変化が速い。
  記憶で書かず、その時点の公式ドキュメントを確認する
- パスワードをコードにハードコードしない。ローカルは `.dev.vars`、本番は `wrangler secret`
- 続柄の表記は戸籍に合わせる。「次男」ではなく**「二男」**
