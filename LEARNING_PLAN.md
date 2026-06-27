# Git Worktree 学習計画

## git worktree とは

1つのリポジトリに対して、**複数の作業ディレクトリ（worktree）を同時に紐づける**機能。

通常のブランチ切り替えでは `git stash` や `git checkout` が必要だが、worktree を使うと：
- ブランチ A で作業中のまま、ブランチ B を別ディレクトリで同時に開ける
- スタッシュ不要で複数ブランチを並行作業できる
- CI/CD ビルド中に別ブランチの作業を続けられる

### 主なユースケース

| ユースケース | 説明 |
|---|---|
| 並行機能開発 | feature ブランチと main を同時に開いて作業 |
| 緊急バグ修正 | 作業中の変更を保持したまま hotfix ブランチを開く |
| PR レビュー | 自分のブランチを離れず、レビュー対象ブランチをチェックアウト |
| ビルド確認 | ビルド中のブランチとは別のブランチで開発を続ける |

---

## 学習ステップ

### Step 0: この学習計画ファイルを作成してコミット（完了）

```bash
git add LEARNING_PLAN.md
git commit -m "docs: add git worktree learning plan"
```

---

### Step 1: ベースファイルを作る

main ブランチに練習用ファイルを追加してコミットする。
worktree で変更する「対象」を用意する下準備。

```bash
# ファイルを作成・編集後
git add .
git commit -m "feat: add base files for worktree practice"
```

**確認:**
```bash
git log --oneline
```

---

### Step 2: worktree を作成する

新しいブランチと worktree を同時に作成する。

```bash
# 新しいブランチ + worktree を同時に作成
git worktree add ../worktree-feature feature/add-header

# 一覧を確認
git worktree list
```

**確認ポイント:**
- `../worktree-feature` ディレクトリが作られている
- `worktree-feature/` 内に `.git` ファイル（シンボリックリンク）がある
- `git branch` で `feature/add-header` が見える

```bash
ls ../worktree-feature
cat ../worktree-feature/.git   # "gitdir: .../worktree-practice/.git/worktrees/..." と表示される
git branch
```

---

### Step 3: 2つのブランチで同時に作業する

**シナリオ:** main でバグ修正しながら、feature ブランチで新機能開発

```
worktree-practice/      ← main ブランチ（バグ修正担当）
worktree-feature/       ← feature/add-header ブランチ（新機能担当）
```

```bash
# main ブランチで作業（worktree-practice/ ディレクトリ）
echo "bugfix content" >> README.md
git add README.md
git commit -m "fix: fix a bug on main"

# feature ブランチで作業（worktree-feature/ ディレクトリに移動して）
cd ../worktree-feature
echo "<header>Hello</header>" >> index.html
git add index.html
git commit -m "feat: add header to index.html"
```

**確認:** それぞれのディレクトリで `git log --oneline` を実行すると、異なるコミット履歴が見える。

---

### Step 4: worktree を削除する

```bash
# 方法1: remove コマンド（推奨）
git worktree remove ../worktree-feature

# 方法2: ディレクトリ削除後に prune
# rm -rf ../worktree-feature
# git worktree prune

# 削除後の確認
git worktree list
```

**注意:** `git worktree remove` はディレクトリが clean でないと失敗する。
強制削除する場合は `--force` オプションを使う。

```bash
git worktree remove --force ../worktree-feature
```

---

### Step 5: 既存ブランチを worktree に追加する（応用）

```bash
# 既存ブランチを worktree として checkout
git worktree add ../worktree-review feature/add-header

# 確認したら削除
git worktree remove ../worktree-review
```

**ユースケース:** PR レビュー時に「今のブランチを離れずにレビュー対象を確認したい」場面。

---

## まとめ: よく使うコマンド

```bash
git worktree add <path> <branch>   # worktree を新規作成
git worktree list                  # 一覧表示
git worktree remove <path>         # 削除
git worktree prune                 # 不要な参照をクリーンアップ
```
