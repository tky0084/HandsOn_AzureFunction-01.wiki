## 概要
AzureFunctionを使用して、チャットアプリを実装する
* リアルタイム要素として、Azure SignalR Serviceを使用する
* アプリの構築は、ローカル環境でNode.Jsを使用して作成
* デプロイ時は、Azure Functions Core Toolsを使用して行う
* デプロイ後、認証機能をMicrosoft Entra ID のユーザーがログインできるように設定
<br><br>
## 事前準備
* ローカル環境にAzure Functions Core Tools のインストール
* ローカル環境にNocde.jsのインストール

### SignalRの作成
1. Azure Portal にログインする。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/936c50c7-6536-49fa-a7ae-147d064a808f" />
<br><br>
2. 検索バーで「SignalR」と入力して検索し、表示されたサービスを選択する。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/48238af5-0511-4a3c-b79e-e4c89160464a" />
<br><br>
3. SignalR Service の概要ページで [作成] をクリックする。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/0486951e-a00a-4341-bb8a-b96bd5b2c237" />
<br><br>
4. 以下の情報を入力してください：<br>
サブスクリプション：subscription-spoke-a<br>
リソース グループ:rg-defender-test-function-01(新規作成)<br>
リソース名：sigir-defender-test-function-01<br>
リージョン：Canada Central<br>
価格レベル：Free_F1<br>
サービス モード：Serverless<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/e7fa3d41-f849-4e57-8556-c3fc33eec534" />
<br><br>
5. [確認および作成] を選択<br>
入力内容を確認し、問題がなければ [作成] をクリックする。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/0d954815-84a2-473d-8d28-0229a8d79416" />
<br>  
<br>

***

### 関数アプリの作成
1. Azure Portal で検索バーで「関数アプリ」と入力して検索し、表示されたサービスを選択する。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/6d7f0117-5374-4957-8002-83da741a6b92" />
<br><br>
2. 関数アプリ の概要ページで [作成] をクリックする。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/fb7f1152-259a-43c2-a951-f6c38bc1775b" />
<br><br>
3. ホスティングオプションは「従量課金」を選択<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/8bff8492-6213-49a1-9bd0-5cff003e0122" />
<br><br>
4. 以下の情報を入力：<br>
サブスクリプション：subscription-spoke-a<br>
リソース グループ:rg-defender-test-function-01<br>
関数アプリ名:func-defender-test-function-01<br>
オペレーティングシステム：Linux<br>
ランタイム スタック:Node.js<br>
リージョン:Canada Central<br>
<br><br>
5. 入力内容を確認し、問題がなければ [作成] をクリックする。<br>
※　デフォルトでは、関数アプリと同じリソース グループに新しい Azure Storage アカウントが自動的に作成されます。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/2fa736ef-1b47-48fe-968f-14ad8e330bb0" />
<br><br>

***

### ローカル環境でアプリケーションの作成
1. ローカル環境にて、VsCodeでコマンドプロンプトを開き、プロジェクトのルート フォルダーを作成し移動する<br>

```
mkdir testfunction
```


```
cd testFunction
```


<img width="960" height="1020" alt="image" src="https://github.com/user-attachments/assets/0de9ff48-6de9-4e1f-bd13-7389eff409c2" />


2. 下記コマンドで新しい JavaScript Functions プロジェクトを作成する

```
func init --worker-runtime node --language javascript --name my-app --model V4
```

<img width="960" height="1020" alt="image" src="https://github.com/user-attachments/assets/ee2052d6-e8bf-4803-80dc-55ad113854a9" />


### 接続文字列の確認
1. Azure portal でストレージ アカウントに移動する。<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/bb66298b-a6ea-4cf9-acd3-2d07293705d3" />
<br><br>
   
2. [セキュリティ と ネットワーク] セクションで、[アクセス キー] 設定を見つけます。 <br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/c3f6c8cd-514c-47f8-af28-52640970c102" />
<br><br>
  
3.接続文字列の右側にある [コピー] ボタンを選択して控える  
<br><br>
 
4. Azure portalで「sigir-defender-test-function-01」を開く
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/08b9cdb3-10ef-4890-afa2-7720bd9bb32b" />
<br><br>

5. [設定] セクションで、[キー] 設定を見つけます。
<br><br>


6.  接続文字列の右側にある [コピー] ボタンを選択して控える 
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/291850d7-e44d-4ac9-aff0-6c5ab9961cad" />


***

### ローカルでサンプルアプリの構築
1.標準PCにて、VisualStudioCodeを立ち上げ、File →　open folderを押下し、「C:\Users\ohashit\testfunction」のフォルダを開く
<img width="960" height="1020" alt="image" src="https://github.com/user-attachments/assets/f27ae0fe-4647-4e4c-8de7-095d12b02c23" />
<br><br>

2. local.settings.jsonを開き、下記の内容にすべて変更する

```
{
  "IsEncrypted": false,
  "Values": {`
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "AzureWebJobsStorage": "<ストレージアカウントの接続文字列>",
    "AzureSignalRConnectionString": "<SignalRの接続文字列>"
  }
}
```

<br><br>
3. コマンドプロンプトにて以下のコマンドを実行する

```
func new --template "HTTP trigger" --name negotiate
```

2. VsCodeにて、src/functions/negotiate.js を開き、コンテンツを次のように更新する。

```
const { app } = require('@azure/functions');
const { readFile } = require('fs/promises');

app.http('index', {
    methods: ['GET'],
    authLevel: 'anonymous',
    handler: async (context) => {
        const content = await readFile('index.html', 'utf8', (err, data) => {
            if (err) {
                context.err(err)
                return
            }
        });

        return {
            status: 200,
            headers: {
                'Content-Type': 'text/html'
            },
            body: content,
        };
    }
});
```


4. コマンドプロンプトにて以下のコマンドを実行する

```
func new --name sendMessage --template "Http trigger"
```


5. VsCodeにて、src/functions/sendMessage.js を開き、コンテンツを次のように更新する。

```
const { app, input } = require('@azure/functions');

const inputSignalR = input.generic({
    type: 'signalRConnectionInfo',
    name: 'connectionInfo',
    hubName: 'default',
    connectionStringSetting: 'AzureSignalRConnectionString',
});

app.post('negotiate', {
    authLevel: 'anonymous',
    handler: (request, context) => {
        return { body: JSON.stringify(context.extraInputs.get(inputSignalR)) }
    },
    route: 'negotiate',
    extraInputs: [inputSignalR],
});
```

<br><br>
6. ルートディレクトリ配下にindex.htmlファイルを作成し下記の内容で作成する
https://github.com/aspnet/AzureSignalR-samples/blob/da0aca70f490f3d8f4c220d0c88466b6048ebf65/samples/ServerlessChatWithAuth/content/index.html
<br><br>

7. コマンドプロンプトにて以下のコマンドを実行する

```
func new --name index --template "Http trigger"
```

<br><br>
8. VsCodeにて、src/functions/index.js を開き、コンテンツを次のように更新する。

```
const { app } = require('@azure/functions');
const { rea+K29:K30dFile } = require('fs/promises');

app.http('index', {
    methods: ['GET'],
    authLevel: 'anonymous',
    handler: async (context) => {
        const content = await readFile('index.html', 'utf8', (err, data) => {
            if (err) {
                context.err(err)
                return
            }
        });

        return {
            status: 200,
            headers: {
                'Content-Type': 'text/html'
            },
            body: content,
        };
    }
});"
```


### ローカル環境でサンプルアプリを動かす
1.コマンドプロンプトで下記を実行

```
func start
```

<br>
2.Web ブラウザーで http://localhost:7071/api/index を開く。
<img width="927" height="514" alt="image" src="https://github.com/user-attachments/assets/07ddb7df-b0c1-4a85-a991-7408c5977b12" />
<br><br>

3. 実行できたら、コマンドプロンプトはCtrl + Cで止める"
<br>

***

### AzureFunctionでデプロイ
1. VsCodeでsrc/functions/negotiate.js ファイルを開く


2. ファイルの3 -8行の内容を下記のように編集する

```
const inputSignalR = input.generic({
    type: 'signalRConnectionInfo',
    name: 'connectionInfo',
    hubName: 'default',
    connectionStringSetting: 'AzureSignalRConnectionString',
    userId: '{headers.x-ms-client-principal-name}'
});
```


3. コマンドプロンプトで、以下のコマンドを使用して関数アプリを Azure にデプロイする。

```func azure functionapp publish func-defender-test-function-01 --publish-local-settings```

***

### Azureのユーザーがログインするように、認証機能を実装
1. Azure portal で、関数アプリ「func-defender-test-function-01」のリソース ページに移動する
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/2b2bf21c-c958-43e4-ae95-3b0d19a648d6" />
<br><br>


2.[設定]>[認証] の順に選択する
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/3ac8c35c-c02d-4b11-bc0b-8260e371e2bb" />
<br><br>


3.[ID プロバイダーの追加] を選択する<br><br>
4.ID プロバイダー の一覧で、Microsoft を選択する。<br>
クライアント シークレットの有効期限は「推奨: 180 日」を設定<br>
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/e5b8bf2a-fc65-4404-a601-df4cc1b443e7" />
<br><br>


6. 下記URLにアクセスして、アプリが動作することを確認する<br>
https://func-defender-test-function-01.azurewebsites.net/api/index<br><br>

<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/8f836ad7-81fa-4429-aa90-7add992a18bc" />
