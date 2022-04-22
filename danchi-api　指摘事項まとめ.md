## 全般
- 全体的にクラス・メソッドの説明(javadoc的なの)が欲しいっす！　
- なんか共通したフォーマッター入れても良いかも・・？
   - lint,prettier あたり？
- 変数名が分かりづらい
````
例えばkickRequestToMicroCMS.ts の以下の変数とか
const apiId = event.path.split("/")[2];　// ここに入っているのはmusicsかblogsという文字列

これの変数名を rootPath とかにするだけでも相当認識齟齬が減るんじゃないかなあと思った。
後続の処理を追わないと何を表している変数なのか全く分からないのが問題
````
- 命名規則の統一
````
responseBuilder.ts　みたいなちょこちょこキャメルケースで命名されているクラスがあったり・・・
````
- handler -> Controller -> Service という流れでも良いかもと思った(Repository不要)
    - https://learntutorials.net/ja/node-js/topic/10785/expressjs%E3%81%AE%E3%83%AB%E3%83%BC%E3%83%88%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9---%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E6%A7%8B%E9%80%A0
    - lamdaHandler : api-gatewayからリクエストを受け取って必要なコントローラーを呼ぶ
    - Controller : 必要なデータを返してくれるサービスを呼ぶ(localでの検証時は直接叩く)
    - Service : DBなどの外部コンポーネントを呼ぶ 
- レイヤーパッケージが必ずしも正解ではないので混乱しそうならフラットパッケージでも良いと思った
    - [Springだけど参考](https://github.com/dev-fjk/employee-count-batch/tree/master/src/main/java/batch/count/employee)
````
controller
service
lambda
handler
utiliy
interfaces 
entity(model系のクラスを入れる)

みたいな
````

- 三項演算子の書き方
````
下の書き方の方が見やすいかなと思うんだけどどうだろう・・？
前)
const result = id ?
   await repository.fetch(event.pathParameters?.id || "")
:
 await repository.fetchList(event.queryStringParameters || {})

修正後)
const result = id 
    ? await repository.fetch(event.pathParameters?.id || "")
    : await repository.fetchList(event.queryStringParameters || {})
````


## ファイル/パッケージ周りについて
- パッケージ命名
````
パッケージは複数形にしなくても良いかな？と思った。(ディレクトリ切っている時点で複数あるのは分かるので)
utilities -> utility
repositoies -> repository

ただ、jsの予約語にひっかかるなどの理由があれば複数形でもいいと思った。
````

- kickRequestToMicroCMS.ts 
````
メインの実行クラス的な立ち位置だと思うので srcパッケージ直下に置いても良いのかなと思ったり？
パット見どのファイルがベースで処理が始まるのか分かりづらそうと思った。
````

- utilitiesパッケージ
````
共通処理をなんでもかんでもutilitiesパッケージに突っ込みすぎかな？と思いました。

基本的に~Utilというクラスは他のクラスに依存しないクラスを指します(アプリケーションのどこから呼ばれても常に同じ処理を行うクラス)
1: staticメソッドしか持たない
2: インスタンスの生成が不要

例えばDBServiceみたいな　インスタンスの生成が必要なクラスについては シンプルにserviceってディレクトリ切ってそっちに配置した方が良いかな？

後は handlerComUtil.ts とかはhandlersパッケージの配下に配置して ExceptionHandler.ts　みたいな命名でも良いのかなと思ったり

※ResponseBuilder.tsとかHandlerComUtil.tsとかはController造るならControllerと同じディレクトリに配置で良いと思った
````

# 質問系
## Containerパッケージについて
このパッケージって何のためにあるんでしょ・・？<br>
DI採用できるならDI採用しても良いかなと思います。　今しげが手動で作っているシングルトンインスタンスを<br>
作成するようなロジックをよしなにやってくれるのがDIなので・・・

## エラーハンドリング回りについて
ちょっとエラー周りをどう処理しているのかが読み取れず・・・
例えば　lambdaAuthorizerHandler.ts クラスでJWTがなかった場合(! tokenの分岐に入る場合) httpのステータスコードは何で返るかな？
L42~
````
    try {
        if( ! token) {
            throw new Error(`[ERROR]No token was set. request type = ${event.type}`)
        }
        
        // Authorizationヘッダーから取っている関係でbearer文字列があるため除去する
        const tokenValue = token.replace(/^([b,B]earer|[b,B]asic) /, "")
        const effect = tokenValue === process.env.AUTHORIZATION_KEY? "Allow": "Deny";
        response = authorizerResponseBuilder(event, effect);
    } catch(e) {
        console.error(e);
        response = authorizerResponseBuilder(event, "Deny");
    }

※ もし500エラーとして返るならかなり問題あり。 サーバーじゃなくてリクエスト側のエラーなので・・・
````

## ブランチ運用
- develop/mainブランチについて
````
develop という命名でいいんじゃないかなあと・・・
そもそも初回リリース前なので masterから直で feature/機能名ってブランチ切ってそこで開発で良いと思いました。

採用するgit flowにもよるんだけど
・developは作業用ブランチにしない
・developブランチに向けてtaskブランチやfeatureブランチからPRを出す
・まとめてリリースしないといけない内容をdevelopブランチにまとめる　が一般的かなと・・・

参考: https://atmarkit.itmedia.co.jp/ait/articles/1708/01/news015.html
````

個人開発ならgit hub flow一択かなあと思ったり

※masterから直で作業ブランチ切る手法


## まとめ
node.js全然分からんけどざっくり見た感じの問題点は以下かな？
- 複数人で開発した際に死ぬ造りであること
   - 出来れば mainブランチ以外では AWSにデプロイしない造りにしたい・・・
- 全般的にプログラムの流れが分かりづらいこと
- HTTPステータスコード周り(何でもかんでも400とか500で返してないか？)

造りに一貫性と方向性を持たせる意味でも何かしらフレームワーク採用しても良いんじゃないかなあとは思った。

例えばSpringの場合
- ControllerからはServiceを呼ぶ
- ServiceからはRepositoryを呼ぶ

みたいな感じで 処理の流れに応じたルールがあるので 直ぐに処理の流れが読み取れる　という利点があるよー

