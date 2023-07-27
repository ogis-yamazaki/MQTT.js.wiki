## _storeProcessingQueue

pub, sub, unsub のイベントをキューとして保持するもの。
主に、再接続時などの再送中に、新イベントが割り込まないようにキューにいれている。

何らかのackが返ってきたときに, キューの先頭を処理する

``_storeProcessingQueue`` はオンメモリオブジェクトで、clinet生成時に作成される。

キューへの追加は次のタイミング
- pub (qos0も)
- sub
- unsub

onConnectで初期化される

再接続時の再送中には``_storeProcessing が true``となっているので、そのタイミングで発生した新規のイベントは全てキューに登録され、接続が終わるまで後回しになる


## outgoing

オンメモリオブジェクト
MAPオブジェクトでMessageId がキー、callbackがバリュー。
QoS1, QoS2 のpublishと、sub,unsubで利用される.

callbackを管理するためのもの。


## outgoingStore

MessageId がキー、バリューがメッセージ本体（packet）のMAPオブジェクト.
送信中に切断が発生した場合を想定していて、再接続時にここからメッセージの再送を行う.

デフォルトはStoreというオブジェクトが設定されるが、level-dbやindexedDBなど
外部のデータストアが使える。
その時は``mqtt-level-store`` というnpmモジュールを利用する。


