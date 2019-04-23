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
ポートIDとストリームIDをAPIクライアントで管理せず、RESTgw側にて管理します。
RESTgwにて空いているポート、ストリームIDを取得し、空いている箇所（先頭から線形探索）で新規セッションを埋めます。

### GET | ストリーム情報の取得
- ``GET /api/v1/dynamic?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}``

**必須項目**
 * source_ip
 * source_port
 * destination_ip
 * destination_port

### POST | ストリームの作成
- ``POST /api/v1/dynamic?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}``

**必須項目**
 * source_ip
 * source_port
 * destination_ip
 * destination_port

### PUT | ストリームの変更
- ``PUT /api/v1/dynamic?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}&[new_s_ip={new_source_ip}]&[new_s_port={new_source_port}]&[new_d_ip={new_destination_ip}]&[new_destination_port={new_destination_port}]``

**必須項目**
 * source_ip
 * source_port
 * destination_ip
 * destination_port

### DELETE | ストリームの削除
- ``DELETE /api/v1/dynamic?s_ip={source_ip}&s_port={source_port}&d_ip={destination_ip}&d_port={destination_port}``

**必須項目**
 * source_ip
 * source_port
 * destination_ip
 * destination_port