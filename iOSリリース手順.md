## iOSリリースビルド
### pod install
ライブラリを更新
```
cd platforms/ios
pod install
```
### xcodeでビルド
1. .xcworkspaceファイルをxcodeで開く
2. サインイン設定
teamを選択
![image](https://github.com/user-attachments/assets/314fd2e7-2a9b-4df1-b3d4-f16739f153d0)
サインイン方法をApple developmentに設定
![image](https://github.com/user-attachments/assets/2abe4574-5bde-4713-a447-2eb16900d265)

3. product -> archiveを選択しリリース用ビルドを作成, アップロード
![image](https://github.com/user-attachments/assets/77f5ea31-87ce-434a-9f23-5c74104606da)
