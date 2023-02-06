https://docs.flutter.dev/reference/flutter-cli<br>

# flutter doctor -v

flutterのインストール状態やバージョンを確認するコマンド。<br>

# flutter pub get

`pubspec.yml`に記載後に`flutter pub get`というコマンドを実行する必要がある<br>
ただし、vscodeで作業をしている場合は、`pubspec.yml`を保存すると、自動でパッケージの取得が行われる (ターミナル上で確認可能)<br>

<img width="814" alt="スクリーンショット 2022-01-29 16 23 56" src="https://user-images.githubusercontent.com/16476224/151651858-4f26890c-81f9-455a-8201-962ec8d72080.png">

# flutter pub add [PUB_NAME]

最新バージョンのライブラリを追加する<br>
CLIで実行が正常終了すれば、`pubspec.yaml`がアップデートされるので確認する！<br>

example: <br>
[pub_link](https://pub.dev/packages/english_words)<br>
<p>
<img width="825" alt="スクリーンショット 2022-01-30 21 18 51" src="https://user-images.githubusercontent.com/16476224/151699329-cb0ae2c3-d95e-4ec5-825d-4925d90f07b4.png">
<img width="942" alt="スクリーンショット 2022-01-30 21 19 03" src="https://user-images.githubusercontent.com/16476224/151699326-c8f02f5a-4093-4be5-9e5d-d0b3c1c3daae.png">
</p>

# flutter pub remove [PUB_NAME]
パッケージのアンインストール

# flutter create --org [APPLICATION_ID] [PROJECT_NAME]

CLIでflutterプロジェクトを作成する (application idあり)<br>
ex:
```
flutter create --org com.kouzoh.mercari mercari_app
```
application id, bundle idのネーミングルールは以下の通り<br>
- 2つ以上のセグメント(１つ以上のドット)が必要
- 各セグメントは文字で始まる必要がある
- 使用できる文字は英数字のみ(a-z, A-Z, 0-9)

# flutter create [PROJECT_NAME]

CLIでflutterプロジェクトを作成する (application idなし)<br>
ex:
```
flutter create mercari_app
```


# flutter run

アプリ実行を行う<br>

# flutter packages pub run build_runner build
自動生成ファイルの作成<br>

# flutter packages pub run build_runner build --delete-conflicting-outputs
オプション付き<br>
https://youtu.be/RaThk0fiphA?t=131<br>

# flutter packages pub run build_runner watch
自動生成ファイルの作成(変更を監視)<br>

# flutter run --no-sound-null-safety
Null saftyを考慮せずにアプリ実行する


# flutter build apk --debug
gradleでいう、`assembleDebug`が実行される。デバッグapkの作成

# flutter build apk —release
gradleでいう、`assembleRelease`が実行される。リリースapkの作成

# flutter build web --release
web用のリリースビルド

# flutter pub upgrade
pubspec.yamlファイルで登録しているパッケージを全部最新版にアップグレードする

# flutter pub upgrade パッケージ名
pubspec.yamlファイルで登録している指定のパッケージだけをアップグレードする

# flutter pub downgrade
pubspec.yamlファイルで登録しているパッケージを全部ダウングレードする

# flutter pub downgrade パッケージ名
pubspec.yamlファイルで登録している指定のパッケージだけをダウングレードする

# flutter pub outdated
どのパッケージをアップデートすればいいのか確認できる。

- Current：自分が今使っているバージョン
- Upgradable：アップグレードできる安定版のバージョン
- Resolvable：自分が使っている他のパッケージとの整合性を考慮した上で、アップグレードできるバージョン
- Latest：β版も含めた最新版
<img width="800" alt="スクリーンショット 2023-02-05 20 19 41" src="https://user-images.githubusercontent.com/16476224/216815770-d2321eef-a95c-4d1c-a67d-a520f6da5a75.png">