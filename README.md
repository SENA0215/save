# ひろばチャット（公開用・アカウント登録不要）

URLを共有すると、誰でも同じ公開チャットに参加できる小さなWebアプリです。
利用者はアカウント登録やログイン操作をしません。Firebase Authenticationの匿名認証を裏側で使い、Firestoreで全員のメッセージを同期します。

## 公開までに必要な設定

このフォルダのファイルだけでは、まだインターネット上に公開されません。共有チャットにはデータベースとホスティング先が必要です。

### 1. Firebaseプロジェクトを作成
1. https://console.firebase.google.com/ を開き、Googleアカウントでプロジェクトを作成。
2. プロジェクトにWebアプリを追加し、表示される `firebaseConfig` をコピー。
3. `index.html` 内の `firebaseConfig` の4項目（apiKey / authDomain / projectId / appId）を自分の値に置き換える。

### 2. Firebaseの機能を有効化
1. Authentication → Sign-in method → Anonymous を有効化。
2. Firestore Database → データベースを作成。
3. プロジェクト直下の `firestore.rules` の内容をFirestoreのルールに反映する。

### 3. Hostingで公開
1. Node.jsをインストール。
2. ターミナルでこのフォルダに移動して実行：

```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy
```

3. 表示された `https://....web.app` のURLを友だちに共有する。

## 注意
- このチャットは公開ルームです。URLを知っている人は投稿を読んだり書いたりできます。
- ニックネームは端末内に保存されます。アカウント登録ではありません。
- 個人情報、住所、電話番号、パスワードなどは投稿しないでください。
- 投稿の削除・通報・管理者モデレーションは、この最小版にはまだありません。
- Firebaseの利用量によっては料金が発生する場合があります。公開前に料金プランと利用上限を確認してください。
- `apiKey` はFirebase Webアプリ設定の一部ですが、Firestoreの安全性は必ずルールで守ってください。上記ルールは匿名ログイン済みユーザーだけに読み書きを許可し、投稿者UIDの偽装を防ぎます。
