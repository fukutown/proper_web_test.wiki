## docker開発環境構築手順
```bash
# cloneしたディレクトリに移動
cd ~/Desktop/workspace/proper_web_test

# docker-compseを実行する
# Makefileの中にdocker環境を構築するコマンドを仕込んでいる
make run

# 作業後に実行するコマンド
make stop
```

## フロントエンド環境構築手順
```bash
# 必要なライブラリを取得してローカル環境にnode_modulesを作成する
npm install

# サーバを立ち上げる
npm run serve
```

本番環境：http://localhost:80    
開発環境：http://localhost:8080