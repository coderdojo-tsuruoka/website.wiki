# 開発環境の作り方

ここでは関連する情報と共に、概要を記載しています。<br />
不明点はチャンピオンやメンター、すでに使用している人などに相談してください。

## GitHubの登録

プログラム類を共有するサービスのGitHubを利用します。

### GitHubユーザ作成

GitHubユーザをお持ちでない場合、GitHubのユーザ作成が必要です。

#### 必要なもの

- メールアドレス: GitHubに登録する際に必要。[登録時に確認メールを受信し、対応する必要があります。](https://docs.github.com/ja/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/verifying-your-email-address)
- ユーザ名: アルファベット・数字などで作る。GitHub上で他の人が指定していないものにする必要があるので、いくつか候補があるとよい。
- パスワード: GitHubのログインなどに使うパスワード

#### 登録方法

下記ウェブサイトに従って登録する<br/>
https://docs.github.com/ja/get-started/start-your-journey/creating-an-account-on-github

- Freeプランでユーザ作成してください(無料で使用できます)

### チーム登録

CoderDojo Tsuruokaのメンバー登録をします。

チャンピオン(よしきゅー)にユーザ名と共に申し出てください。（設定を行います。）

## Gitのインストール

プログラムを全員と共有するためGitをインストールします。<br />
インストール方法は複数ありますが、以下はおすすめを記載しています。

### Windows

公式サイト( https://gitforwindows.org/ )からインストーラーをダウンロードし、インストールします。

### mac

※XCodeを入れている人は、付属のGitがインストールされていることあるので注意が必要です。Gitが入っているかどうかは「ターミナル」で以下を実行してください。

```
$ git --version
git version X.XX.X    ←このような表示が出る場合はインストール済み
```

Gitがまだ入っていない人は、[Homebrew](https://brew.sh/ja/)を使ってインストールします。

- Homebrewをインストールしていない人は、[Homebrew](Installation_Homebrew)をインストールします。
- 以下のコマンドを実行するとGitがインストールできます。

```
$ brew install git
```

## Github CLIのインストール

GitHubに作成したプログラムを登録する際の認証等に使用します。 - [公式サイト](https://cli.github.com/)


### Windows

- Scoopをインストールしていない人は、[Scoop](Installation_Scoop)をインストールします。
- 下記コマンドを実行し、ScoopからGitHub CLIを入れる
```
$ scoop install gh
```

### mac

パッケージマネージャの「Homebrew」経由でインストールします。

- Homebrewをインストールしていない人は、[Homebrew](Installation_Homebrew)をインストールします。
- 下記コマンドを実行し、HomebrewからGitHub CLIを入れる
```
$ brew install gh	
```

## VSCodeのインストール

プログラムや記事の作成に使用するエディタとしてVisual Studio Code(VSCode)をインストールします。

[こちら](Installaton_VSCode)を見て、インストールします。

## Goのインストール

ホームページ作成で使用しているHugoのモジュール機能を使用するため、Goをインストールします。

公式サイト(英語)からGoを取得し、インストールします。
https://go.dev/doc/install

## Dart Sassのインストール

SassからCSSを生成するために、Dart Sassをインストールします。

(参考: https://gohugo.io/hugo-pipes/transpile-sass-to-css/ )

### Windows

パッケージマネージャの「Scoop」経由でインストールします。

- Scoopをインストールしていない人は、[Scoop](Installation_Scoop)をインストールします。
- 下記コマンドを実行し、ScoopからDart Sassを入れる
```
$ scoop install sass
```

### mac

パッケージマネージャの「Homebrew」経由でインストールします。

- Homebrewをインストールしていない人は、[Homebrew](Installation_Homebrew)をインストールします。
- 下記コマンドを実行し、HomebrewからDart Sassを入れる
```
$ brew install sass/sass/sass
```

## Hugoのインストール

### Windows

- Scoopをインストールしていない人は、[Scoop](Installation_Scoop)をインストールします。
- 下記コマンドを実行し、ScoopからHugoを入れる
```
$ scoop install hugo-extended
```

### mac

パッケージマネージャの「Homebrew」経由でインストールします。

- Homebrewをインストールしていない人は、[Homebrew](Installation_Homebrew)をインストールします。
- 下記コマンドを実行し、HomebrewからHugoを入れる
```
$ brew install hugo
```

## その他

詳細や内容の確認はHugo公式サイトを参照してください。

Windows: https://gohugo.io/installation/windows/
mac: https://gohugo.io/installation/macos/