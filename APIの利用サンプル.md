## IDエンドポイントでの利用

### 新規RTPフローの登録

```bash
curl -XPOST 'localhost/api/v1/id/0:0?s_ip=192.168.0.10&s_port=10000&d_ip=192.168.0.11&d_port=12000'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": true,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 2269885851
  }
}
```

Packet sentが増加していることを確認

```text
Port statistics ====================================
Statistics for port 0 ------------------------------
Packets sent:                      148
Packets received:                    0
Packets dropped:                     0
Aggregate statistics ===============================
Total packets sent:                148
Total packets received:              0
Total packets dropped:               0
====================================================
```

### RTPフローの確認

```bash
curl -XGET 'localhost/api/v1/id/0:0'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": true,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 2269885851
  }
}
```

### RTPフローの削除

```bash
 curl -XDELETE 'localhost/api/v1/id/0:0'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": false,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 2269885851
  }
}
```

削除の確認

```bash
curl -XGET 'localhost/api/v1/id/0:0'
```

```json
{
  "error": "port id 0 : session id 0 does not active",
  "port_id": 0,
  "result": 404,
  "session_id": 0
}
```

## 動的エンドポイントでの利用

### 新規RTPフローの登録
```bash
curl -XPOST 'localhost/api/v1/dynamic?s_ip=192.168.0.10&s_port=10000&d_ip=192.168.0.11&d_port=12000'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": true,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 3247105424
  }
}
```

すでに存在する4タプルの場合は登録はできない
```bash
curl -XPOST 'localhost/api/v1/dynamic?s_ip=192.168.0.10&s_port=10000&d_ip=192.168.0.11&d_port=12000'
```

```json
{
  "error": "port id:0 session id:0 is already exist",
  "port_id": 0,
  "result": 409,
  "session_id": 0
}
```


### RTPフローの確認（検索）

```bash
curl -XGET 'localhost/api/v1/dynamic?s_ip=192.168.0.10&s_port=10000&d_ip=192.168.0.11&d_port=12000'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": true,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 3247105424
  }
}
```

### RTPフローの削除

```bash
curl -XDELETE 'localhost/api/v1/dynamic?s_ip=192.168.0.10&s_port=10000&d_ip=192.168.0.11&d_port=12000'
```

```json
{
  "port_id": 0,
  "result": 200,
  "session_id": 0,
  "state": {
    "dst": {
      "ip": "192.168.0.11",
      "port": 12000
    },
    "enabled": false,
    "src": {
      "ip": "192.168.0.10",
      "port": 10000
    },
    "start_timestamp": 3247105424
  }
}
```