## 仕様の記述について
パラメータの値域の記述については、以下のルールとする。

|記述|意味|
|---|---|
|ID文字列|Javascript の変数名と同じルールの文字列|
|UUID|RFC4122で規定されているユニーク文字列|

パラメータ、オブジェクトのフラグについては以下のルールとする。

|記述|意味|
|---|---|
|必須|必須であり、省略してはならない|
|配列|複数の値の配列である|

# API(Dadget)
更新APIとクリルータ機能を提供するAPIである。execメソッド（更新API）とqueryメソッド（クエリルータ）を提供する。


## (static) getDb メソッド
getDb メソッドは指定されたデータベース名の dadget を取得する。
|引数名|値域|フラグ|仕様|
|---|---|---|---|
|node|ResourceNode|必須|ResourceNodeオブジェクト|
|database|string|必須|データベース名|

## (static) execTransaction メソッド
アトミックな更新に対応するトランザクションを実行する。
callback が Promise.reject を返すか、または Promise 内で例外を投げた場合にロールバックされる。
execMany 及び updateMany は暗黙のトランザクションが行われなくなるため、エラーの場合は処理が途中まで実行された状態の可能性がある。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|node|ResourceNode|必須|ResourceNodeオブジェクト|
|databases|stringの配列|必須|更新するデータベース名のリスト|
|callback|(dadget1, dadget2, ...) => Promise<void>|必須|更新するデータベースのdadgetを受け取りPromiseを返すコールバック|

## exec メソッド
exec メソッドはコンテキストマネージャの Rest API を呼び出してトランザクション要求を実行する。
成功すると、トランザクションオブジェクトを返す。以下の引数を取る。また、トランザクション要求のコミットに成功すると、これをトランザクションログに追加し、サブセットの更新マネージャやスレーブのコンテキストマネージャに向けてpublishする。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|csn|整数|必須|トランザクションの前提となるコンテキスト通番(トランザクションの type が "insert" で重複のない UUID の場合は 0 を指定できる。それ以外の場合は更新するオブジェクトを取得、または重複IDが存在ないことを確認した query メソッドを実行した時の[結果オブジェクト](https://github.com/chip-in/dadget/wiki/API%E4%BB%95%E6%A7%98#%E7%B5%90%E6%9E%9C%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88)のcsn。)|
|request|トランザクション要求|必須|トランザクションの内容を持つオブジェクト|
|options|更新オプション|任意|処理を制御するオプションのオブジェクト|

## execMany メソッド
execMany メソッドはコンテキストマネージャの Rest API を呼び出して複数のトランザクション要求を実行する。
明示的なトランザクションがない場合、暗黙のトランザクション内で実行される。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|csn|整数|必須|exec メソッドのcsnと同じ|
|requests|トランザクション要求の配列|必須|トランザクションの内容を持つオブジェクトの配列|
|options|更新オプション|任意|処理を制御するオプションのオブジェクト|

## updateMany メソッド
updateMany メソッドはクエリーで取得した結果に対し更新オペレーターを適用して更新する。
明示的なトランザクションがない場合、暗黙のトランザクション内で実行される。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|query|オブジェクト|必須|mongoDBと同じクエリーオブジェクト|
|operator|オブジェクト|必須|更新内容を記述するオペレータ。意味はmongoDB に準ずる。|

オペレータは下記に対応している。
* $currentDate
* $inc
* $min
* $max
* $mul
* $rename
* $set
* $setOnInsert
* $unset
* $addToSet
* $pop
* $push
* $pushAll
* $pull
* $pullAll
* $bit

## トランザクション要求(TransactionRequest)
トランザクション要求には insert, update, delete の三種類がある。オブジェクトの属性は以下の通り。
insertの場合は target に UUID または ID文字列を使用できるが、ID文字列を使用する場合にはすでに使用されていないか登録前にユーザが検索して確認する必要がある。サーバでは保護CSN以前のチェックは行われないため、重複ID登録はDB障害が発生する可能性がある。

|属性名|値域|フラグ|仕様|
|---|---|---|---|
|type|列挙値|必須|insert, update, upsert, replace, delete のいずれか|
|target|UUID または ID文字列|必須|RFC4122 準拠のUUIDであり、オブジェクトの_id属性の値である。|
|new|オブジェクト|insert, upsert, replaceのとき|追加するオブジェクト。中身の形式は自由であるが、chip-in で予約されている _id, csn の2つの属性を含んでいてはいけない|
|before|オブジェクト|update, delete のとき(任意)|更新/削除するオブジェクトの直前の値（前提となるコンテキスト通番での値）。省略時可能であるが、指定された場合は同時更新の衝突検出が可能となる。|
|operator|オブジェクト|update, upsert のとき|更新内容を記述するオペレータ。意味はmongoDB に準ずる。|

### upsert
* 対象オブジェクトはtargetでの_id指定
* 存在しない場合は newを登録
* 存在する場合はoperatorが指定されていればoperatorで更新、なければnewの属性でトップレベルのみの merge

### replace
* 対象オブジェクトはtargetでの_id指定
* 存在しない場合は newを登録、存在する場合はnewのオブジェクトに置き換え

## トランザクションオブジェクト(TransactionObject)
トランザクションオブジェクトはトランザクション要求オブジェクトに以下の属性を追加したものである。

|属性名|値域|仕様|
|---|---|---|
|csn|64bit整数|トランザクションをコミットしたコンテキスト通番|
|datetime|日時型|トランザクションをコミットした時刻|
|beforeDigest|64bit整数|1個前のトランザクションオブジェクトのdigestの値|
|digest|文字列|ジャーナルチェックのためのUUID|

データベースは、その更新回数を示すコンテキスト通番をカウントすることにより、マルチバージョンでの不整合を防いでいるが、これに加えて、スプリットブレインを検知したり、スプリットブレインからの復旧を最適化するために、トランザクションオブジェクトにハッシュ値と更新時刻を含めている。digestを比較することで、コンテキスト通番が同じでもスプリットブレインしている場合はそれを検知できる。

## 更新オプション(ExecOptions)

|属性名|値域|フラグ|仕様|
|---|---|---|---|
|continueOnUniqueError|ブール値|任意|ユニーク制約エラーの場合にスキップして処理を継続する。（_idは不可）|
|upsertOnUniqueError|ブール値|任意|insertでユニーク制約エラーの場合にupsertを実行する。（ユニーク制約は一つのみ可）|
|replaceOnUniqueError|ブール値|任意|insertでユニーク制約エラーの場合にreplaceを実行する。（ユニーク制約は一つのみ可）|

## queryメソッド
query メソッドはクエリルータを呼び出して、問い合わせを行い、結果オブジェクトを返す。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|query|オブジェクト|必須|mongoDBと同じクエリーオブジェクト|
|sort|オブジェクト|任意|mongoDBと同じソートオブジェクト|
|limit|数値|任意|最大取得件数|
|offset|数値|任意|開始位置|
|csn|数値|任意|問い合わせの前提CSN|
|csnMode|"strict"/"latest"|任意|問い合わせの前提CSNの意味付け|
|projection|オブジェクト|任意|mongoDBと同じprojectionオブジェクト|

csnMode に "strict" が指定されている場合、csn の指定は必須で指定されたリビジョンのデータベースに対して問い合わせを行った結果を返す。csnMode に”latest" が指定されている場合（デフォルト）、最新のリビジョンのデータベースに問い合わせを行うが、その結果の CSN が csn に指定された値より小さければ、 csn の値にリビジョンアップされるのを待って、リビジョンアップ後のデータベースに対して問い合わせた結果を返す。

## countメソッド
count メソッドはクエリルータを呼び出して、問い合わせを行い、件数を返す。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|query|オブジェクト|必須|mongoDBと同じクエリーオブジェクト|
|csn|数値|任意|問い合わせの前提CSN|
|csnMode|"strict"/"latest"|任意|問い合わせの前提CSNの意味付け|

## addUpdateListenerメソッド
addUpdateListener メソッドはデータベースの更新通知のリスナを登録し、removeUpdateListener に渡すための id を返す。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|listener|関数|必須|更新があった場合、csn を引数にしてこの関数を呼び出す|
|minInterval|数値|任意|通知の間隔の最小値をミリ秒で指定|

## removeUpdateListenerメソッド
removeUpdateListener メソッドはデータベースの更新通知のリスナを解除する。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|id|文字列|必須|addUpdateListener で登録したときの戻り値|

## fetchUpdateDetailsメソッド
fetchUpdateDetails メソッドは指定されたcsnでの更新内容を取得する。

|引数名|値域|フラグ|仕様|
|---|---|---|---|
|csn|数値|必須|UpdateListenerで受け取ったcsn|

fetchUpdateDetails メソッドは下記のオブジェクトの配列を返す。

|属性名|値域|仕様|
|---|---|---|
|type|文字列|insert, update, delete, upsert, replace, truncate等|
|target|ID文字列|オブジェクトの_id属性の値|
|csn|数値|CSN|
|data|オブジェクト|対象データ|

## fetchLatestCsnメソッド
fetchLatestCsn メソッドは最新のCSNを取得する。

|引数名|値域|フラグ|仕様|
|---|---|---|---|

## clearメソッド
clear メソッドはデータを削除し、空にする。

|引数名|値域|フラグ|仕様|
|---|---|---|---|


## 複数のサブセットに対する検索
Dadget は複数のサブセットに対して検索を行うため、サブセットのメタデータに従って問い合わせを行い、結果を合成する。具体的には、以下の手順となる。

1. サブセット系を優先度順に並べ、以下の手順で処理する
1. サブセット系に対して問い合わせを実行して抽出し、以下の手順 (3-6) により、新しく作成したクエリ式と結果の一部を取得する
1. サブセットのクエリと問い合わせのクエリの論理積をとって、空集合となる場合は問い合わせクエリと空集合を返す
1. 1個目のサブセット系の場合は、結果のCSNを2個目以降の前提CSNとする
1. サブセットのクエリと問い合わせのクエリの論理積を満たす検索結果を取得する
1. 問い合わせのクエリとサブセットのクエリの否定の論理積を作成し、新しく作成したクエリ式を返す
1. 新しく作成したクエリ式が空集合でない場合は、上記手順を繰り返す
1. 新しく作成したクエリ式が空集合である場合は、得られた結果をマージして最終結果を得る

サブセット系への問い合わせは、対応するクエリハンドラを呼び出すことで行われる。クエリハンドラは同じサブセットのサブセットストレージに対して REST API でクエリ処理を委譲する。
このとき、ローカルのサブセットストレージが優先して利用される。リモートのサブセットストレージについては、コアノードのルータによって、負荷分散が行われる。リモートのサブセットストレージに対する呼び出しは逆接続RESTである。
サブセットストレージはクエリの前提CSNとスナップショットのCSNを比較し、スナップショットのほうが新しい場合は、トランザクションジャーナルを参照して、結果をロールバックし、前提CSNに合わせた結果を返す。

## 結果オブジェクト
結果オブジェクトはトランザクション要求オブジェクトに以下の属性を追加したものである。

|属性名|値域|仕様|
|---|---|---|
|csn|64bit整数|トランザクションをコミットしたコンテキスト通番(execおよびexecManyメソッドにはこのcsnを渡す)|
|resultSet|オブジェクトの配列|クエリに合致したオブジェクトの配列|
|restQuery|クエリ|問い合わせに対するオブジェクトを全て列挙できなかった場合に、残った集合に対するクエリ（サブセットのクエリハンドラの場合のみで、APIからの返却時は undefined）|


# 動作シナリオ
構成情報の例に示した構成情報が登録されている場合の動作の例を示す。
以下は Promise による非同期化や、パラメータからの転記、ループ、構造化、抽象化については省略し、故意に同期的な呼び出しで、具体的なパラメータ値で記載している。

## 初期化
### サーバ側 index.js

	import ResourceNode from 'chip-in/ResourceNode';
	import Dadget from '@chip-in/dadget';

	node = new ResourceNode("https://test-core.chip-in.net", "db-server");
	node.setBasicAuthorization("user@chip-in.net","password");
	Dadget.registerServiceClasses(node);;

	node.start();

### クライアント側 index.js

	import ResourceNode from 'chip-in/ResourceNode';
	import Dadget from '@chip-in/dadget';
	import alertEditor from './alertEditor';

	// SAML でログイン済み（=cookie あり）なので、Basic認証は不要
	node = new ResourceNode("https://test-core.chip-in.net", "alert-editor");
	Dadget.registerServiceClasses(node);
	node.registerServiceClasses({ alertEditor });

	node.start();

## 更新処理
Web UI がオブジェクトを追加する場合は以下のように呼び出す。

	id = uuidGen();
	dadget = Dadget.getDb(node, "alerts");
	dadget.exec(0,{
	  type:"insert",
	  target: id,
	  new: {
	    alertClass:"EvacuationOrder",
	    date:"2017-08-07T10:23:24",
	    title: "土砂災害の危険性に対する避難準備"
	    // 省略
	  })
	  .then(result => {
	    // 登録に成功したときの処理
	  })

トランザクションを使用する場合

	id = uuidGen();
	Dadget.execTransaction(node, ["alerts"], (alerts) => {
	  return alerts.exec(0,{
	    type:"insert",
	    target: id,
	    new: {
	      alertClass:"EvacuationOrder",
	      date:"2017-08-07T10:23:24",
	      title: "土砂災害の危険性に対する避難準備"
	      // 省略
	    })
	})

## 問い合わせ処理
Web UI が一覧表示する場合は以下のように呼び出す。

	dadget = Dadget.getDb(node, "alerts");
	dadget.query({alertClass:"EvacuationOrder", date:{$gt:"2017-08-07T10:23:24"}})
	.then((resultSet) => {
	  //検索完了後の処理
	});
