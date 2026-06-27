# Git Worktree 学習計画

## git worktree とは

1つのリポジトリに対して、**複数の作業ディレクトリ（worktree）を同時に紐づける**機能。

通常のブランチ切り替えでは `git stash` や `git checkout` が必要だが、worktree を使うと：
- ブランチ A で作業中のまま、ブランチ B を別ディレクトリで同時に開ける
- スタッシュ不要で複数ブランチを並行作業できる
- CI/CD ビルド中に別ブランチの作業を続けられる

### このプロジェクトのディレクトリ構成

```
demo/
├── worktree-practice/   ← リポジトリ本体（init ブランチ）※直接編集しない
├── worktree-main/       ← main ブランチ用 worktree
└── worktree-feature/    ← feature ブランチ用 worktree
```

`worktree-practice/` はリポジトリのハブ（.git を持つ本体）として機能させ、
実際の作業はすべて worktree（別ディレクトリ）で行う。

### SourceTree との使い方

> `git worktree` コマンドは SourceTree が GUI でサポートしていないため、
> **worktree の作成・削除はターミナルで行う**。
> 作成後のディレクトリは SourceTree の「ローカルリポジトリを追加」で開ける。

### 主なユースケース

| ユースケース | 説明 |
|---|---|
| 並行機能開発 | feature ブランチと main を同時に開いて作業 |
| 緊急バグ修正 | 作業中の変更を保持したまま hotfix ブランチを開く |
| PR レビュー | 自分のブランチを離れず、レビュー対象ブランチをチェックアウト |

---

## コミットメッセージルール

- **日本語で書く**
- 英語プレフィックス（feat:, fix:, docs:）は使わない
- 例: `"練習用HTMLファイルを追加"` / `"バグ修正: テキストを修正"`

---

## 学習ステップ

### Step 0: リポジトリをworktree優先構成にする

`worktree-practice/` を `init` ブランチに切り替えて、main を worktree として追加する。

```bash
# ターミナルで実行（worktree-practice/ 内）
git checkout -b init
git worktree add ../worktree-main main
git worktree list
```

**SourceTree で確認:**
1. SourceTree でこのリポジトリを開く → 現在のブランチが `init` になっている
2. 「新規」→「ローカルリポジトリを追加」で `../worktree-main` を追加
3. `worktree-main` タブが `main` ブランチで開く

---

### Step 1: ベースファイルを作る

`worktree-main/` に移動して練習用ファイルを追加してコミット。
worktree で変更する「対象」を用意する下準備。

```bash
# worktree-main/ ディレクトリで作業
cd ../worktree-main
# index.html を作成・編集後
git add .
git commit -m "練習用HTMLファイルを追加"
```

**SourceTree で確認:**
- `worktree-main` タブのコミットグラフに新しいコミットが積まれることを確認

---

### Step 2: feature worktree を作成する

```bash
# ターミナルで実行（どのディレクトリからでも可）
git worktree add ../worktree-feature feature/ヘッダー追加
git worktree list
```

**SourceTree で確認:**
1. 「新規」→「ローカルリポジトリを追加」で `../worktree-feature` を追加
2. SourceTree 上に 3 つのリポジトリタブが並ぶ
   - `worktree-practice`（init ブランチ、ハブ）
   - `worktree-main`（main ブランチ）
   - `worktree-feature`（feature/ヘッダー追加 ブランチ）
3. `worktree-practice` タブの左サイドバー「ブランチ」に全ブランチが表示される

---

### Step 3: 2つのブランチで同時に作業する

**シナリオ:** main でバグ修正しながら、feature で新機能開発

```
worktree-main/      ← main ブランチ（バグ修正）
worktree-feature/   ← feature/ヘッダー追加 ブランチ（新機能）
```

- `worktree-main/` で `index.html` を修正 → コミット `"バグ修正: テキストを修正"`
- `worktree-feature/` で `<header>` タグを追加 → コミット `"機能追加: ヘッダーを追加"`

**SourceTree で確認:**
- 2 つのタブを切り替えると、コミットグラフが分岐しているのがわかる
- ブランチ切り替え不要で両方の変更が保持されている

---

### Step 4: worktree を削除する

```bash
git worktree remove ../worktree-feature
git worktree list
```

**注意:** 未コミットの変更があると失敗する（`--force` で強制削除）

**SourceTree で確認:**
- `worktree-feature` タブを閉じる（「ブックマークを削除」）
- `feature/ヘッダー追加` ブランチは**リポジトリに残る**（worktree とブランチは別物）

---

### Step 5: 既存ブランチを worktree に追加する（応用）

PR レビュー時に「今のブランチを離れずにレビュー対象を確認したい」場面。

```bash
git worktree add ../worktree-review feature/ヘッダー追加

# 確認後、片付け
git worktree remove ../worktree-review
```

---

## よく使うコマンド

```bash
git worktree add <path> <branch>   # worktree を新規作成
git worktree list                  # 一覧表示
git worktree remove <path>         # 削除
git worktree prune                 # 不要な参照をクリーンアップ
```
