# Git Worktree 学習計画

## git worktree とは

1つのリポジトリに対して、**複数の作業ディレクトリ（worktree）を同時に紐づける**機能。

通常のブランチ切り替えでは `git stash` や `git checkout` が必要だが、worktree を使うと：
- ブランチ A で作業中のまま、ブランチ B を別ディレクトリで同時に開ける
- スタッシュ不要で複数ブランチを並行作業できる

### このプロジェクトのディレクトリ構成

```
demo/
├── worktree-practice/   ← リポジトリ本体（init ブランチ）※直接編集しない
├── worktree-main/       ← main ブランチ用 worktree（参照・確認用）
└── worktree-feature/    ← feature ブランチ用 worktree（作業用、作業後に削除）
```

### SourceTree との使い方

> `git worktree` コマンドは SourceTree が GUI でサポートしていないため、
> **worktree の作成・削除はターミナルで行う**。
> 作成後のディレクトリは SourceTree の「ローカルリポジトリを追加」で開ける。

### worktree-main/ の位置づけ

`worktree-main/` は main ブランチへ**直接コミットする場所ではない**。
PR マージ後に `git pull` して最新状態を確認・参照するための窓口として使う。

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

## 実際のワークフロー

```
feature worktree で作業
    ↓
main が進んでいたら rebase（コンフリクトがあれば解消）
    ↓
git push（rebase 後は --force-with-lease）
    ↓
GitHub で PR 作成 → レビュー → main にマージ
    ↓
worktree-main/ で git pull（最新 main を取得）
    ↓
worktree-feature/ を削除（後片付け）
```

---

## 学習ステップ

### Step 0: リポジトリを worktree 優先構成にする（完了）

`worktree-practice/` を `init` ブランチに切り替えて、main を worktree として追加。

```bash
git checkout -b init
git worktree add ../worktree-main main
git worktree list
```

**ポイント:** 同じブランチを2つの worktree で同時に checkout はできない。
`worktree-practice/` が main を掴んでいると `../worktree-main` に main を追加できないため、
`init` ブランチを作ってプレースホルダーとして使う。

---

### Step 1: ベースファイルを作る（完了）

初期セットアップとして main に直接追加（例外的な直接コミット）。

```bash
# worktree-main/ で作業
git add .
git commit -m "練習用HTMLファイルを追加"
```

---

### Step 2: feature worktree を作成する（完了）

既存ブランチは `git worktree add <path> <branch>`、
新規ブランチは `-b` フラグが必要。また、**main の最新から分岐させること**。

```bash
# main の最新から分岐して worktree 作成
git worktree add -b feature/ブランチ名 ../worktree-feature main
git worktree list
```

**SourceTree で確認:**
1. 「新規」→「ローカルリポジトリを追加」で `../worktree-feature` を追加
2. SourceTree 上に複数のリポジトリタブが並ぶ

---

### Step 3: 2つのブランチで同時に作業する（完了）

```
worktree-main/      ← main ブランチ（参照・確認用）
worktree-feature/   ← feature ブランチ（作業用）
```

**SourceTree で確認:**
- 2 つのタブを切り替えると、コミットグラフが分岐しているのがわかる
- ブランチ切り替え不要で両方の変更が保持されている

---

### Step 4: feature ブランチを push する（完了）

```bash
git push -u origin feature/ブランチ名
```

---

### Step 5: main が進んでいたら rebase する（完了）

feature ブランチが分岐した後に main が進んでいる場合、そのまま PR を出すと
Files changed に意図しない差分（main の変更が消えるように見える）が混入する。
rebase で main の最新に追いつかせてから PR を出す。

```bash
# worktree-feature/ で実行
git rebase main
# コンフリクトがあれば解消 → git add → git rebase --continue

# rebase 後は履歴が書き換わるため force push が必要
git push --force-with-lease
```

**rebase vs merge:**
- rebase → 履歴がきれいな一本線になる（推奨）
- merge → マージコミットが残る

---

### Step 6: GitHub で PR を作成・マージする（完了）

```bash
gh pr create \
  --base main \
  --head feature/ブランチ名 \
  --title "タイトル" \
  --body "説明"
```

---

### Step 7: worktree-main/ で git pull する（完了）

```bash
git -C ../worktree-main pull
```

**SourceTree で確認:**
- `worktree-main` タブで「プル」→ feature のコミットが main のグラフに現れる

---

### Step 8: worktree-feature/ を削除する（完了）

```bash
git worktree remove ../worktree-feature
git worktree list

# ブランチも削除する場合
git branch -d feature/ブランチ名
git push origin --delete feature/ブランチ名
```

**注意:** 未コミットの変更があると `remove` は失敗する（`--force` で強制削除）

---

## よく使うコマンド

```bash
git worktree add -b <branch> <path> <base>  # 新規ブランチで worktree 作成
git worktree add <path> <branch>            # 既存ブランチで worktree 作成
git worktree list                           # 一覧表示
git worktree remove <path>                  # 削除
git worktree prune                          # 不要な参照をクリーンアップ
```
