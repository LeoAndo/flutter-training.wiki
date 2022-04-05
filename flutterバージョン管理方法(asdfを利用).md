# asdf をインストールする

ターミナルにて以下のコマンドを実行する
ex: mac + brewの場合
```
$ brew install asdf
```

# pathを通す
ex: zsh
```
echo -e "\n. $(brew --prefix asdf)/asdf.sh" >> ${ZDOTDIR:-~}/.zshrc
source ~/.zshrc
```

# プロジェクトで使用するFlutterバージョンをインストールする
Flutterプロジェクトのルートディレクトリ直下にある `.tool-versions` に記載されているバージョンをインストールする

```
# 初回のみ
$ asdf plugin add flutter

// .tool-versionsに記載されているversionをinstallする
$ asdf install

// 明示的にバージョンを指定してインストールする例
$ asdf install flutter 2.8.1-stable
```

# Flutterプロジェクトのルートで以下のコマンドを実行する
```
$ asdf local flutter 2.8.1-stable

# バージョン確認 (.tool-versionsに記載されているversionが結果として表示されれば設定完了！)
$ flutter --version
```

# 補足

※VScodeの場合、VScodeの設定(settings.json)で使用するflutterSDKの場所を変更する必要があります。
settings.json
```
    // Flutterプロジェクトのバージョン管理のため、asdfを指定
    //"dart.flutterSdkPath": "/Users/ando/flutter", // ブラウザを指定する
    "dart.flutterSdkPath": "/Users/ando/.asdf/installs/flutter/",
```
<img width="1031" alt="スクリーンショット 2022-04-05 17 05 55" src="https://user-images.githubusercontent.com/16476224/161708279-7d5ced1f-a980-45ca-bb86-3043f56f1c54.png">
