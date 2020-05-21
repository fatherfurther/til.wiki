## git  
  * git branch -a                     ： ブランチ一覧の表示  
  * git branch -vv                    ： リモート追跡ブランチとの紐づけ確認
  * git checkout -q [branch]          ： ブランチのチェックアウト  
  * git branch --delete [branch]      ： ローカルブランチの削除  
  * git push --delete origin [branch] ： リモートブランチの削除  
  * git fetch --prune                 ： 削除されたブランチの同期？
  * [本番環境でpullしたらコンフリクト？解決法３パターン！](https://qiita.com/15grmr/items/433ee3b47828aaad32a8)  
    * 強制PULL  
      1. リモートの最新を取ってきておいて・・
        $ git fetch origin master
      1. masterを、リモート追跡のmasterに強制的に合わせる
        $ git reset --hard origin/master