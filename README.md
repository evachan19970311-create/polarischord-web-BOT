# PolarisChord Web Notification BOT

既存のQAP通知と、PolaBaseの新規登録・スコア登録エラー通知を扱います。

## PolaBase連携

`POST /notify` に `Authorization: Bearer <DISCORD_NOTIFY_API_TOKEN>` を指定します。

- `source`: `score_tool`
- 新規登録: `event_type=bookmarklet`, `level=info`, `is_initial=true`
- 登録エラー: `event_type=bookmarklet_error`, `level=error`
- `event_id`: 任意の英数字・`_:.-`、最大128文字。同じsource・event_type・event_idは再送しても1回だけ送信します。
- 新規登録先: `DISCORD_CHANNEL_SCORE_LOG`
- エラー先: `DISCORD_CHANNEL_SCORE_ERROR_LOG`。未設定なら通常ログのチャンネルを使用します。

SupabaseのEdge Function Secretsには以下を設定します。秘密の値をリポジトリに保存しないでください。

- `DISCORD_NOTIFY_API_URL`: `https://polarischord-web-bot.onrender.com/notify`
- `DISCORD_NOTIFY_API_TOKEN`: Renderの同名設定と同じAPI認証用トークン。DiscordのBOTトークンとは別です。

重複防止はプロセス内メモリで最大5,000件、成功後24時間保持します。再起動時はリセットされます。失敗した通知は再送可能です。既存のevent_idを持たない通知も従来通り受け付けます。

`GET /health` はBOTの接続状態・通知先設定の有無・RenderのコミットIDを返します。認証用トークンの一部は返しません。

## PolaChart連携（レビュー待ち・譜面報告）

PolaChart（`polarischord-chart-viewer`）のサーバーAPIから、既存の `POST https://polarischord-web-bot.onrender.com/notify` を呼びます。新しいDiscord Webhookは必要ありません。

- `source=polachart`
- `event_type=chart_review_requested`: レビュー申請成功時（楽曲・難易度・申請者・公開管理ページ）
- `event_type=chart_report_created`: 新規譜面報告登録時（楽曲・難易度・カテゴリ・小節・コメント抜粋・報告管理ページ）
- `event_type=chart_published`: 公開トランザクション成功時（新規/更新公開、楽曲・難易度・公開担当者・公開日時・公開譜面へのリンク）
- `event_type=chart_unpublished`: 公開レコードを実際に削除した時（楽曲・難易度・取り消し担当者・取り消し日時・公開管理へのリンク）
- `event_id`: 既存の24時間メモリ内重複防止を利用
- 認証は既存の `DISCORD_NOTIFY_API_TOKEN` を共用。**Discord Botトークンとは別**。

通知先の優先順位：
- レビュー待ち：`DISCORD_CHANNEL_POLACHART_REVIEW_LOG` → `DISCORD_CHANNEL_POLACHART_LOG` → 専用チャンネル `1576898863997001808`
- 譜面報告：`DISCORD_CHANNEL_POLACHART_REPORT_LOG` → `DISCORD_CHANNEL_POLACHART_LOG` → 専用チャンネル `1576898863997001808`

PolaChartの通知先はユーザー指定の **`1576898863997001808`** を標準設定とします。これは公開チャンネルIDであり、認証用シークレットではありません。Renderの環境変数で上書きも可能です。**PolaBase・PolaQの通知先は変更せず、既存のスコア通知チャンネルへのフォールバックは行いません。**PolaChartのメッセージではDiscordのメンションを無効化します。

Render側で任意の `POLACHART_NOTIFY_API_TOKEN` を設定すると、**PolaChartだけに使用できる個別トークン**を追加できます。既存の `DISCORD_NOTIFY_API_TOKEN` は変更しないため、PolaBase・PolaQの既存通知には影響しません。

PolaChart Vercel側には、Renderの `POLACHART_NOTIFY_API_TOKEN` と**同じ値**を `POLACHART_RENDERBOT_API_TOKEN` として**サーバー専用の環境変数**に設定します。必要なら `POLACHART_RENDERBOT_NOTIFY_URL` に同Botの `https://polarischord-web-bot.onrender.com/notify` を設定できます。既定URLはコードに持ちます。トークンをフロントの環境変数やリポジトリに保存しないこと。

## 通知の表示

- PolaBase: プレイヤー名、Crew ID、登録日時を表示。エラー時は発生日時・エラー内容を先に、処理箇所・エラーコードを下部に表示。Public ID、DBのテーブル名、保存先は表示しません。
- PolaQ: 楽曲名、難易度、達成日時、プレイヤー一覧を表示。管理アカウント名、実行日時、logidを「操作情報」にまとめます。
- PolaQの編集: 変更した項目だけを「変更前 → 変更後」で表示。削除は削除前の記録を使用します。
- プレイヤーは1人1行、未登録のCrew IDは「未登録」と表示します。
- 日付だけの達成記録に時刻を補いません。オフセット付き日時は日本時間へ変換し、GASの日本時間文字列はそのまま扱います。
- 失敗ログを成功通知として表示せず、エラーチャンネルへ送ります。通知に記録・管理アカウント・logidがない場合は推測せず「取得できませんでした」と表示します。
- エラーの発生時刻が届かない場合は、実際の発生時刻と混同しないよう「通知受信日時」を表示します。

## テスト

`npm ci` と `npm test` を実行します。通知APIのテストはDiscordクライアントの送信を置き換えるため、実際のDiscordチャンネルには投稿しません。
