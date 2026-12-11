# Hi, I'm maton

![maton — Building for my community.](docs/images/profile-header.svg)

身近な「ちょっと不便」を、コードで使いやすく。  
[TCU-CTRL](https://github.com/TCU-CTRL) で、部の活動を支える Discord Bot を作っています。  
現在は長期インターンにも参加しています。

[X][x] · [読書メーター][books] · [Gitty][gitty]

## Featured project

### 抽選アンナちゃん / Chusen-Anna

**「次、誰が発表する？」を、ボタンひとつの参加表明から。**

LT や進捗報告の発表者・順番を決める Discord Bot。  
発表できる人が自分で参加表明し、部のマスコット「アンナちゃん」がその中から抽選します。

![抽選アンナちゃんの操作フロー：セッション開始、ボタンで参加表明、重複なしで抽選。選出済みの人を除いて次の抽選へ進みます。](docs/images/chusen-anna-flow.svg)

| 使う人のために | できること |
| :--- | :--- |
| 自分のタイミングで参加 | ボタンで参加・取り消し。途中参加にも対応 |
| 順番をスムーズに決定 | 複数人の抽選と、選出済みメンバーを除く連続抽選 |
| 先に発表したい人にも対応 | 「早めに発表する」ボタンで立候補 |
| 発表中も時間がわかる | 発表時間の指定と、終了予定の相対時刻表示 |

TypeScript · Cloudflare Workers · Workers KV · Discord Interactions · Vitest

常駐プロセスを持たず、Discord の HTTP Interactions を Workers で処理する構成です。
抽選ルールを純粋関数として分離し、コマンドやボタンの処理とは独立してテストできるようにしています。

[ソースコードを見る →](https://github.com/TCU-CTRL/Chusen-Anna) · [使い方・設計を読む →](https://github.com/TCU-CTRL/Chusen-Anna#使い方)

## Toolbox

Web・アプリ開発から、自動化やインフラまで。

| 領域 | 技術 |
| :--- | :--- |
| Web | TypeScript / JavaScript / React / Next.js |
| App | Swift / Flutter |
| Backend | Python / PHP / Laravel / Ruby / Rails |
| Infrastructure | Cloudflare Workers / Docker / AWS |
| AI coding tools | Claude Code / Codex |

## Activity

![maton369 の GitHub コントリビューションを四季の配色で立体的に表示したグラフ](profile-3d-contrib/profile-season-animate.svg)

[x]: https://x.com/maton_Bridge
[books]: https://bookmeter.com/users/1511026
[gitty]: https://gitty-code.com/user/maton369
