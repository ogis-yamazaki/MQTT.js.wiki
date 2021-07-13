テストは8種類ある。
1から5までのテストは、共通部分をabstract_clinet.jsに切り分けている。

1. test/client.js
   - import abstract_client.js
2. test/client_mqtt5.js
   - import abstract_client.js
3. test/secure_client.js
   - import abstract_client.js
4. test/websocket_client.js
   - import abstract_client.js
5. test/unique_message_id_provider_client.js
   - import abstract_client.js
6. test/store.js
   - import abstract_store.js
7. test/mqtt_store.js
8. test/message-id-provider.js

テスト用brokerは基本的にtest/server_helpers_for_client_tests.js のserverBuilder関数で作成している。
意図的にbrokerから切断させたり、エラーを返したりするテストでは、serverBuilderを介さず, MqttServerのオブジェクトを直接作成する。

次のように、個別にテストを動かせる。

```
npm-run mocha  test/websocket_client.js
npm-run mocha  test/client_mqtt5.js
```