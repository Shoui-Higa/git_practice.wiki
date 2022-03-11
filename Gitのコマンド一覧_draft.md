#### 現在入ってるブランチを確認<br>
`$ git branch -a`<br>

#### ブランチを切り替える<br>
`$ git branch ブランチ名`<br>

#### 新しいブランチを作成<br>
`$ git checkout -b ブランチ名`<br>

#### mainのprogを自分のブランチに持ってくる<br>
`$ git pull origin 自分のブランチ名`<br>

#### 作成、変更したファイルを追跡対象になっているか確認<br>
`$ git states`<br>

#### git statesで赤色で表示されたファイルを追跡対象にする<br>
`$ git add ディレクトリ/ファイル名`<br>

#### コメントをつけてコミットする<br>
`$ git commit -m "コメント"`<br>

#### 最後に投稿する<br>
`$ git push origin ブランチ名`<br>

#### ブランチをグラフで確認する<br>
`$ git log --graph`<br>