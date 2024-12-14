## Androidリリースビルド
1. リリースビルドコマンドでリリースビルドを作成する
```
cordova build android --release
```
2. gradleでビルドできることを確認する
```
cd ./platform/android
./gradlew build
```
※ビルドできない場合はJava等のバージョンを確認

3. AndroidStudioでプロジェクトを開き、著名を行う
- 1. Build -> Generate Signed ...
- 2. keystoreファイルを選択し署名を行う  
※play consoleに登録済のkeystoreで署名しないとaabアップロード時に弾かれる  
前回利用したkeystoreファイル、パスワードを紛失してしまった場合はキーストアを再度登録する必要がある  
https://developer.android.com/studio/publish/app-signing?hl=ja#app-signing-google-play
![image](https://github.com/user-attachments/assets/17d54c19-69e8-4f98-abb3-2cd838991268)

4. play consoleからaabファイルをアップロードする
![image](https://github.com/user-attachments/assets/c2b1d5e2-a22a-4e57-82ca-ea6db965f5dd)