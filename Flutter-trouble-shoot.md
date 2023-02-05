# Q1. iOSビルドが突如できなくなった
## A1. Xcodeとflutterプロジェクトのクリーンを行う
- Xcodeプロジェクトを開き、「Project>Clean Build Folder」を行う
- 次のコマンドを入力し、プロジェクトをクリーンする
```
flutter clean
```

# Q2. iOS エミュレータが起動できず、「SpringBoardが予期しない理由で終了しました。」と表示され、xcodeやvscodeからシミュレータが立ち上がらない。

## A1. シミュレータのキャッシュ削除を行う

「Unable to boot the iOS simulator」をキーワードにググると、iOSシミュレータが起動しない時のエラー対応の参考サイトが見つかりました。<br>
キャッシュが悪さしているかもしれないので、ターミナルから「rm -rf ~/Library/Developer/CoreSimulator/Caches/*」を実行してキャッシュを削除してみる。<br>
参考サイト：https://zenn.dev/ytdrep/articles/bd17c040a952cc<br>