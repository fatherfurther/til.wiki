## ESLint  

### 設定  
* Express + TypeScriptの場合  
 1. ESLintのインストール（グローバルにインストール済み）  
      ※ローカルインストールの場合は`package.json`へ"lint": "eslint src"の一文を記載することでコマンドのPathが通る（[参考](https://qiita.com/Mount/items/5f8196b891444575b7db)）。
 1. 初期化（npx eslint --init）=>`.eslintrc.json`を生成  
 1. [`.eslintrc.json`の設定変更1](https://qiita.com/uhooi/items/f22b53b6e39228fc4826#設定ファイルの編集typescriptのみ)  

     ```
       "rules": {
           "no-unused-vars": "off",
           "@typescript-eslint/no-unused-vars": ["error", {
             "vars": "all",
             "args": "after-used",
             "ignoreRestSiblings": false
           }] 
       }
     ```

 1. [`.eslintrc.json`の設定変更2](https://khalilstemmler.com/blogs/typescript/eslint-for-typescript/)  
     ```
       "extends": [
       "eslint:recommended",
       "plugin:@typescript-eslint/eslint-recommended",
       "plugin:@typescript-eslint/recommended"
     ]
     ```
 1. `.eslintignore`を作成し、チェック対象  のディレクトリを設定  
     ```
     node_modules
     build
     ```
 1. VSCode拡張機能[ESLint - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)を導入  


  #### Prettierについて  
  VSCodeの[Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)を導入済み。