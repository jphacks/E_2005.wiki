## 環境構築

### python環境(version >= 3.8)
1. `git clone git@github.com:jphacks/E_2005.git`
2. `pipenv shell` （仮想環境の作成）
3. `pipenv install` （ライブラリインストール）
4. `.env`ファイルを`.env.sample`を**コピー**して作成
5. LINE関係のキーを [@syu-kwsk](https://github.com/syu-kwsk) に聞いてください

### ngrok環境(ローカルデバッグ用)
1. [ngrok公式](https://dashboard.ngrok.com/get-started/setup)に移動
2. zipファイルをダウンロード
3. `unzip [zipファイルのパス]`
4. **[option]** 生成されるngrokの実行ファイルを/usr/bin配下に移動なり、エイリアスなりでコマンドみたいに使えるようにしておく。  
(しない人は以降`ngrok 〇〇`を`[ngroku実行ファイルのパス] 〇〇`と読み替える
5. [Your Auth Token](https://dashboard.ngrok.com/auth/your-authtoken)からトークンをコピー
6. `ngrok authtoken [トークン]`

## 動作確認
### 前提条件
- [Heroku](https://jp.heroku.com/)アカウント作成済み
- [HerokuCLI](https://devcenter.heroku.com/articles/heroku-cli)インストール済み
- [GitHubリポ](https://github.com/jphacks/E_2005), [Herokuリポ](https://dashboard.heroku.com/apps/fraud-checker-test)の両方でコラボレータ登録済み
### Local
1. `ngrok http 5000`
2. 生成された**https**のURLを [@syu-kwsk](https://github.com/syu-kwsk) に連絡
3. `pipenv run python run.py`  
(pipenvで走らせないと環境変数を読み込まないので注意)
### Heroku(1, 2は一回だけ)
1. `heroku login`
2. `heroku git:remote -a fraud-checker-test`
3. Gitでadd, commit
4. `git push heroku [作業中のブランチ名]:master`