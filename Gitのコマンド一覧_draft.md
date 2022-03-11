#現在入ってるブランチを確認

`$ git branch -a`

#新しいブランチを作成

`$ git checkout -b ブランチ名`

#mainのprogを自分のブランチに持ってくる

`$ git pull origin 自分のブランチ名`

#作成、変更したファイルを追跡対象になっているか確認

`$ git states`

#git statesで赤色で表示されたファイルを追跡対象にする

`$ git add ディレクトリ/ファイル名`

#コメントをつけてコミットする

`$ git commit -m "コメント"`

#最後に投稿する

`$ git push origin ブランチ名`

#ブランチをグラフで確認する

`$ git log --graph`