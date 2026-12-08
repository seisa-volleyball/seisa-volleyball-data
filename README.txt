SEISA VOLLEYBALL DATA 2.0
1. Firebase Firestore のルールに firestore.rules の全文を貼り付け公開。
2. GitHub に新規リポジトリを作成し index.html, manifest.json, sw.js, icon.png, icon512.png をアップロード。Settings > Pages > Deploy from a branch > main / root > Save。
3. 公開URLを開く。端末IDをコピー。Firestore データ > members コレクション > ドキュメントIDに端末ID > active (boolean) true を登録。端末ごとに実施。無効化は active false。匿名認証のIDはブラウザデータ削除等で変わる。
4. Firestore データ > players コレクション > 自動ID > name (string) 選手名、active (boolean) true を登録。登録解除は active false。名前変更は過去データに反映されないため注意。
5. 仮名で2端末の同期・未承認端末の拒否・取り消し・CSVをテスト。実データは学校・選手の許可後に登録。公開リポジトリに選手名や端末IDを載せない。
6. iPhone Safari の共有 > ホーム画面に追加。Android Chrome のメニュー > ホーム画面に追加。
制限: 管理者操作はFirebaseコンソールのみ。名前は自己申告。端末IDが入力者の実際の識別子。旧版ローカルデータの自動移行なし。オフラインは初回オンライン接続とキャッシュが必要、実機未検証。Firestore無料枠を超えると利用制限の可能性。ディグ率はAのみの仮設定。ローテーションは手動。保存終了フラグは記録作成者のみ変更可能。他の端末も入力継続可能。
