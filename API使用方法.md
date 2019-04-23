## IDエンドポイント | /api/v1/id/``{port_id}``:``{stream_id}``
ポートとストリームのIDをAPIクライアントで管理して制御する場合に使用します。
また、全ストリームのリセット処理や情報取得などにも利用ができます。

### GET | ストリーム情報の取得
- ``GET /api/v1/id/{port_id}:{stream_id}``

**必須項目**
 * port_id
 * stream_id

### POST | ストリームの作成
- ``POST /api/v1/id/{port_id}:{stream_id}?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}``

**必須項目**
 * port_id
 * stream_id
 * source_ip
 * source_port
 * destination_ip
 * destination_port
### PUT | ストリームの変更
- ``PUT /api/v1/id/{port_id}:{stream_id}?[s_ip={source_ip}]&[s_port={source_port}]&[d_ip={destination_ip}]&[d_port={destination_port}]``

**必須項目**
 * port_id
 * stream_id

### DELETE | ストリームの削除
- ``DELETE /api/v1/id/{port_id}:{stream_id}?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}``

**必須項目**
 * port_id
 * stream_id
 * source_ip
 * source_port
 * destination_ip
 * destination_port

## ダイナミックエンドポイント | ``/api/v1/dynamic``
ポートとストリームのIDをAPIクライアントで管理して制御する場合に使用します。
また、全ストリームのリセット処理や情報取得などにも利用ができます。

### GET | ストリーム情報の取得
### POST | ストリームの作成
### PUT | ストリームの変更
### DELETE | ストリームの削除