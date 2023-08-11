Welcome to the bbs.jpnkn.com wiki!

## BBS.JPNKN.COMに関する質問

### どのようなサーバーを使っていますか？
* 当サービスでは、Amazon Lightsail という VPS サービス及び AWS 関連のサービスをメインに使用しています。
* 当サービスでは、Google Cloud Storage というオブジェクトストレージもバックアップ用途に使用しています。
* Amazon Lightsail の契約プランは月間 80.0USD のプランです。

#### スペック詳細

##### メインサーバー

||スペック|
|---|---|
|CPU|4vCPU Intel(R) Xeon(R) Platinum 8259CL CPU @ 2.50GHz(t3.xlarge)|
|RAM|15698MB|
|SSD|320GB|
|Public IP|3.113.226.132|
|Bandwidth|6TB/Month|
|Zone|ap-northeast-1a|

#### API-SERVER

||スペック|
|---|---|
|CPU|2vCPU Intel(R) Xeon(R) Platinum 8175M CPU @ 2.50GHz(t3.micro)|
|RAM|1024MB|
|SSD|40GB|
|Public IP|52.193.78.203|
|Bandwidth|2TB/Month|
|Zone|ap-northeast-1a|

#### BACKEND-SERVER

||スペック|
|---|---|
|CPU|2vCPU Intel(R) Xeon(R) Platinum 8259CL CPU @ 2.50GHz(t3.small)|
|RAM|2048MB|
|SSD|60GB|
|Bandwidth|3TB/Month|
|Zone|ap-northeast-1a|

### 月間の費用はどれくらいですか？
* 2019年9月分を参考に挙げると約 3.50USD(約391円) です。
* 2019年11月より メインサーバーを 10.0USD(約1090円) のプランに変更しました。
* 2020年5月より API サーバー 3.5USD(約375円) を追加しました。
* 2020年5月より メインサーバーを 20.0USD(約2180円) のプランに変更しました。
* 2020年10月2日より API サーバーを 5.0USD(約545円) のプランに変更しました。
* 2021年3月25日より メインサーバーを 40.0USD(約4360円) のプランに変更しました。
* 2020年6月27日より DEV サーバー 3.5USD(約375円) を追加しました。
* 2021年7月7日より メインサーバーを 80.0USD(約8720円) のプランに変更しました。
* 2023年7月11日より DEV サーバー を廃止して BACKEND サーバー 10USD(約1383円) t3 ファミリーを追加しました。
* 2023年7月24日より API サーバーを t3 ファミリーに変更しました。
* 2023年8月12日より メインサーバーを t3 ファミリーに変更しました。

### 月間のアクセス数はどれくらいですか？
* 40万アクセスを超える日もあれば、2万アクセスほどの日もあります。
* 純粋な読み込み回数をカウントしているのでリロードが入った時もカウントしています。
* 過去最高のアクセス数は1日で9,785,420回でした。(2023/7/23)