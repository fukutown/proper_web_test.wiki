## プルリクまでの流れ
1. ソースコード修正
1. git add
1. git commit
1. git push
1. GitHub上でNew pull reqest

## プルリクについて
* お互いプルリクがあればレビューし合う
* レビューOKの場合にマージ作業を行う

## ブランチ命名規約
* feature_{task}_{name}    
例） `feature_marctown`

## よく使うGitコマンド
### 修正状況の確認
> git status

### コミット対象に追加（ステージングに追加）
* 基本的に1ファイルごと選択して追加する
* git status で赤文字表記だったファイルの中からコミットしたいものを選択していく
```bash
# OK
$ git add x.py y.py z.txt

# NG
$ git add .
```

### コミット（ローカルリポジトリに保存）
> git commit -m "commit_comment"

### プッシュ（リモートリポジトリに保存）
> git push origin {branch_name}