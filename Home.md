## 事前準備
### ローカル環境にAzure Functions Core Tools のインストール


### SignalRの作成
1. Azure Portal にログインする。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/936c50c7-6536-49fa-a7ae-147d064a808f" />
  
2. 検索バーで「SignalR」と入力して検索し、表示されたサービスを選択する。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/48238af5-0511-4a3c-b79e-e4c89160464a" />
  
3. SignalR Service の概要ページで [作成] をクリックする。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/0486951e-a00a-4341-bb8a-b96bd5b2c237" />
  
4. 以下の情報を入力してください：
サブスクリプション：subscription-spoke-a
リソース グループ:rg-defender-test-function-01(新規作成)
リソース名：sigir-defender-test-function-01
リージョン：Canada Central
価格レベル：Free_F1
サービス モード：Serverless
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/e7fa3d41-f849-4e57-8556-c3fc33eec534" />
  
5. [確認および作成] を選択
入力内容を確認し、問題がなければ [作成] をクリックする。"
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/0d954815-84a2-473d-8d28-0229a8d79416" />
  
***
### 関数アプリの作成
1. Azure Portal で検索バーで「関数アプリ」と入力して検索し、表示されたサービスを選択する。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/6d7f0117-5374-4957-8002-83da741a6b92" />
  
2. 関数アプリ の概要ページで [作成] をクリックする。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/fb7f1152-259a-43c2-a951-f6c38bc1775b" />
  
3. ホスティングオプションは「従量課金」を選択
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/8bff8492-6213-49a1-9bd0-5cff003e0122" />
  
4. 以下の情報を入力：
サブスクリプション：subscription-spoke-a
リソース グループ:rg-defender-test-function-01
関数アプリ名:func-defender-test-function-01
オペレーティングシステム：Linux
ランタイム スタック:Node.js
リージョン:Canada Central
  
6. 入力内容を確認し、問題がなければ [作成] をクリックする。
※　デフォルトでは、関数アプリと同じリソース グループに新しい Azure Storage アカウントが自動的に作成されます。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/2fa736ef-1b47-48fe-968f-14ad8e330bb0" />

***
### ローカル環境でアプリケーションの作成
1. ローカル環境にて、VsCodeでコマンドプロンプトを開き、プロジェクトのルート フォルダーを作成し移動する
  
`mkdir testfunction`
  
`cd testFunction`
<img width="960" height="1020" alt="image" src="https://github.com/user-attachments/assets/0de9ff48-6de9-4e1f-bd13-7389eff409c2" />
  
2. 下記コマンドで新しい JavaScript Functions プロジェクトを作成する
`func init --worker-runtime node --language javascript --name my-app --model V4`
  
<img width="960" height="1020" alt="image" src="https://github.com/user-attachments/assets/ee2052d6-e8bf-4803-80dc-55ad113854a9" />
  
### 
1. Azure portal でストレージ アカウントに移動する。
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/bb66298b-a6ea-4cf9-acd3-2d07293705d3" />
   
2. [セキュリティ と ネットワーク] セクションで、[アクセス キー] 設定を見つけます。 
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/c3f6c8cd-514c-47f8-af28-52640970c102" />
  
3.接続文字列の右側にある [コピー] ボタンを選択して控える  
 
4. Azure portalで「sigir-defender-test-function-01」を開く
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/08b9cdb3-10ef-4890-afa2-7720bd9bb32b" />

  
5. [設定] セクションで、[キー] 設定を見つけます。
6.  接続文字列の右側にある [コピー] ボタンを選択して控える 
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/291850d7-e44d-4ac9-aff0-6c5ab9961cad" />

  
1.標準PCにて、VisualStudioCodeを立ち上げ、File →　open folderを押下し、「C:\Users\ohashit\testfunction」のフォルダを開く

2. local.settings.jsonを開き、下記の内容にすべて変更する
{
  ""IsEncrypted"": false,
  ""Values"": {
    ""FUNCTIONS_WORKER_RUNTIME"": ""node"",
    ""AzureWebJobsStorage"": ""<ストレージアカウントの接続文字列>"",
    ""AzureSignalRConnectionString"": ""<SignalRの接続文字列>""
  }
}"
"1. コマンドプロンプトにて以下のコマンドを実行する
func new --template ""HTTP trigger"" --name negotiate

2. VsCodeにて、src/functions/negotiate.js を開き、コンテンツを次のように更新する。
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
});"
"1. コマンドプロンプトにて以下のコマンドを実行する
func new --name sendMessage --template ""Http trigger""

2. VsCodeにて、src/functions/sendMessage.js を開き、コンテンツを次のように更新する。
const { app, output } = require('@azure/functions');

const signalR = output.generic({
    type: 'signalR',
    name: 'signalR',
    hubName: 'default',
    connectionStringSetting: 'AzureSignalRConnectionString',
});

app.http('messages', {
    methods: ['POST'],
    authLevel: 'anonymous',
    extraOutputs: [signalR],
    handler: async (request, context) => {
        const message = await request.json();
        message.sender = request.headers && request.headers.get('x-ms-client-principal-name') || '';

        let recipientUserId = '';
        if (message.recipient) {
            recipientUserId = message.recipient;
            message.isPrivate = true;
        }
        context.extraOutputs.set(signalR,
            {
                'userId': recipientUserId,
                'target': 'newMessage',
                'arguments': [message]
            });
    }
});"
"1. ルートディレクトリ配下にindx.htmlファイルを作成し下記の内容で作成する
https://github.com/aspnet/AzureSignalR-samples/blob/da0aca70f490f3d8f4c220d0c88466b6048ebf65/samples/ServerlessChatWithAuth/content/index.html

2. コマンドプロンプトにて以下のコマンドを実行する
func new --name index --template ""Http trigger""

3. VsCodeにて、src/functions/index.js を開き、コンテンツを次のように更新する。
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
"1.コマンドプロンプトで下記を実行
func start

2.Web ブラウザーで http://localhost:7071/api/index を開く。

3. 実行できたら、コマンドプロンプトはCtrl + Cで止める"
"1. VsCodeでsrc/functions/negotiate.js ファイルを開く
2. ファイルの3 -8行の内容を下記のように編集する
const inputSignalR = input.generic({
    type: 'signalRConnectionInfo',
    name: 'connectionInfo',
    hubName: 'default',
    connectionStringSetting: 'AzureSignalRConnectionString',
    userId: '{headers.x-ms-client-principal-name}'
});"
"1. PowerShellを開く。
2.「az login --tenant 」を実行し、PersolAzureのテナントにて、adminアカウントでログインを行う。
3.「az account set --subscription ""subscription_tenantmovetest_ohashi""」を実行する。
4.「az account show」を実行して、以下のパラメーターになっていることを確認する。
　name：subscription_tenantmovetest_ohashi
　tenantDisplayName：PERSOL HOLDINGS CO., LTD.

2. ルートディレクトリに移動する
cd testFunction

3. 以下のコマンドを使用して関数アプリを Azure にデプロイする。
func azure functionapp publish func-defender-test-function-01 --publish-local-settings"
"1. Azure portal で、関数アプリ「func-defender-test-function-01」のリソース ページに移動する

2.[設定]>[認証] の順に選択する

3.[ID プロバイダーの追加] を選択する

4. クライアント シークレットの有効期限は「推奨: 180 日」を設定

5.ID プロバイダー の一覧で、Microsoft を選択する。 その後、追加を選択する"
"下記URLにアクセスして、アプリが動作することを確認する
https://func-defender-test-function-01.azurewebsites.net/api/index"