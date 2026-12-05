# SpringBoot APをECS/Fargate等で動作させCode系でCI/CDするCloudFormationサンプルテンプレート【ADOT版】

## 1. 構成
### 1.1. システム構成図
* RDB(Aurora Serverless v2 for Postgres)のみ版
    * SpringBootを用いた、BFFアプリケーション、Backendアプリケーション、メッセージ連携バッチアプリケーション、メッセージ連携用スケジュールバッチ起動アプリケーション、ジョブフロー連携バッチアプリケーションを実現した構成が構築される。
        * ECS/Fargate、AWSBatch/Fargateでリードオンリーコンテナで動作するようにしている
    * 通常は、DBとして、RDB(Aurora Serveless v2 for Postgres)のみを使用した構成となっている。
    * なお、下図はECSからのAPログ転送にCloudWatch Logs（awslogsドライバ）を利用した場合の例記載しているが、後述の通り、FireLens+Fluent Bitによるログ転送にも対応している。           

        ![システム構成図](img/ecs.png)    

* DynamoDB併用版
    * BackendアプリケーションをDynamoDBアクセス版のサンプルAPに差し変えることで、ECSからDynamoDBへのアクセスも実現した構成が構築できる。

        ![システム構成図](img/ecs-dynamodb.png)      

### 1.2. 処理方式
* オンラインリアルタイム処理方式
    * BFFアプリケーションからBackendアプリケーションがAPI連携しつつユーザへUIを提供するオンラインリアルタイム処理を実現した構成が構築される

        ![オンラインリアルタイム処理イメージ](img/ecs-online.png) 

* ディレード処理方式    
    * BFFアプリケーションから、SQSを介したメッセージ連携により、バッチアプリケーションのジョブを非同期で実行するディレード処理にも対応している。

        ![ディレード処理イメージ](img/ecs-delayed.png) 

* 純バッチ処理方式 （メッセージ連携）
    * ディレード処理方式と同じ仕組みを利用し、スケジュールイベント（EventBridge Scheduler）により起動したスケジュールバッチ起動用アプリケーションから、SQSを介したメッセージ連携により、バッチアプリケーションのジョブを実行する純バッチ処理にも対応している。 
    
        ![純バッチ処理イメージ](img/ecs-batch.png) 

* 純バッチ処理方式（ジョブフロー連携）
    * スケジュールイベント（EventBridge Scheduler）により起動したジョブフロー（StepFunctions）から、AWS Batch上でコマンドライン実行されるバッチアプリケーションのジョブを実行する純バッチ処理にも対応している。
    
        ![純バッチ処理イメージ](img/ecs-batch-jobflow.png)

* ユーザ認証・認可（OIDC）、API認可（OAuth2.0）
    * [1.4. OIDC/OAuth2.0の対応](#14-oidcoauth20の対応)を参照。


### 1.3. StepFunctionsによるジョブフロー実行制御
* 本サンプルでは、StepFunctionsのステートマシンを使った典型的なジョブフローのパターンを用意している。
    * StepFunctionsから呼ばれるバッチアプリケーションは、AWS Batch上でコマンドライン実行される形で動作するようになっている。
    * 対応する各ジョブのアプリケーションは [sample-batch-jobflow](https://github.com/mysd33/sample-batch-jobflow)のソースコード確認するとよい。

* [Jobflow900](sfn/jobflow900.asl.yaml)
    * Choiceを使った分岐を含む、シンプルなジョブの順序実行の例

    ![ジョブフロー900](img/jobflow900.png)

* [Jobflow910](sfn/jobflow910.asl.yaml)
    * Parallelを使ったジョブの並列実行の例

    ![ジョブフロー910](img/jobflow910.png)

* [Jobflow920](sfn/jobflow920.asl.yaml)
    * Mapを使ったジョブの動的な多重実行の例

    ![ジョブフロー920](img/jobflow920.png)

    * Map内の実行結果1（この例では3件の子ワークフローを実行）

    ![ジョブフロー920_Map1](img/jobflow920_map1.png)

    * Map内の実行結果2（このうち1件の子ワークフローの実行結果の例）

    ![ジョブフロー920_Map2](img/jobflow920_map2.png)

> [!NOTE]
> [AWSの開発者ガイド](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/state-map-distributed.html)にも記載があるように、データセットのサイズが256KiBを超えている」、「ワークフローの実行イベント履歴が25,000 エントリを超えている」、「40回を超える並行イテレーションの同時実行が必要」といった場合には、分散モードの利用が必要になる。また、現在のMapの実装例は、Mapのインプットとなるデータセットを前方のジョブの実行結果として`Output`に保存し、Mapで`Items`を利用して、`$states.input.*`から受け渡すため、Step Functionsのメモリ上で扱っているが、大量のデータ件数を扱うときには、S3に、JSONまたはCSVデータセットを置き、`ItemReader`を利用してMapのインプットとしてS3のパスを指定する方法がある。  
> なお、AWS BatchへのSubmitJobの最大秒間トランザクション数 (TPS)：50は、ハードリミットによるクォータであるため、同時実行数が多い場合には、Mapの`MaxConcurrency`を50以下に設定して制限したり、`WAIT`ステートでランダムな待ち時間を設定し同時実行タイミングをずらしたり、ItemBatcherやAWS Batchの配列ジョブを使って複数のアイテムをまとめて渡しAP側での多重実行（例：Spring BatchのPartitioning Step）を実施する等、処理時間の要件を遵守しつつスロットリングを回避できるような工夫が必要になる場合がある。   

### 1.4. OIDC/OAuth2.0の対応
* OIDCやOAuth2.0の技術を使って、Keycloak、GitHub、Googleなどの認証プロバイダと連携することが可能なサンプルになっている。

* Keycloakは、本番環境相当のECSでクラスタ構成でデプロイできるような[CloudFormationテンプレート](cfn-ecs-keycloak.yaml)になっている。
    * [分散キャッシュ](https://www.keycloak.org/server/caching)の仕組みとして、Infinispanを利用している。
    * クラスタノード間の通信には、Infinispanの各ノード間で7800番ポートを使用し、各ノードの状態を効率的に共有できる。
        * 57800番は障害検知用ポート
    * クラスタに参加する他のノードを検知するのには、デフォルト設定のjdbc-ping方式で追跡するようになっている。
    * ALBを用いたロードバランシングが構成されている。
        * 簡易的な開発用のため、httpでのアクセス構成となっている。httpsでのアクセスはACMやDNSの設定が必要となることから、現状未対応。
        * Keycloakでは、通常の8080/8443でのアクセスとは別に、ヘルスチェックやメトリックス取得用に管理インタフェースが9000番ポートで提供されている。
    * DBは、業務DBと同様に、Aurora Serverless v2 for Postgresを使用している。
        * 個人環境での簡易的な開発用のため、コスト節約で、業務DBのAuroraと共用しているが、本来は別で構築したほうがよい。

    ![Keycloak構成図](img/keycloak.png)


* Keycloakによる認証では、OIDC/OAuth2.0による典型的なフローとサンプルAPでのSpring Security OAuth2.0を使った機能を実装している。
    * ユーザ認証については、認可コードフローを使用したシングルサインオン(SSO)を実現している。
    * シングルサインアウト（SLO）も実現しており、バックチャネルログアウトによるログアウト処理もサポートしている。
        * 複数アプリの実装がないので、Keycloakのアカウント画面からサインアウトすることで、バックチャネルログアウトの動作を確認できる。
    * ログイン成功時は、IDトークンやユーザー情報エンドポイントからのユーザ情報取得、レルムロールに基づくユーザ認可が可能である。
    * アクセストークンのスコープを使ってバックエンドAPI（リソースサーバ）へのAPI認可、イントロスペクションエンドポイントによるアクセストークン検証

* 認可コードフローによるユーザ認証・認可、API認可

    ```mermaid
    sequenceDiagram
        actor User as ユーザ
        participant Agent as User Agent(ブラウザ)
        participant RP as Relying Party(BFF)
        participant Session as セッション（キャッシュサービス等）
        participant RS as Resource Server(Backend)
        participant OP as OpenID Provider(Keycloak)


        User->>Agent: ログイン開始要求    
        activate Agent
        Agent->>RP: ログイン開始要求
        activate RP
        RP-->>Agent: OPの認可エンドポイントへのリダイレクト
        deactivate RP    
        Agent->>OP: 認可エンドポイントへアクセス
        activate OP
            Note right of OP: SSOセッションが存在する場合、ログイン済でログイン画面はスキップ
        OP-->>Agent: ログイン画面表示
        deactivate OP    
        Agent-->>User: ログイン画面表示
        deactivate Agent
        User->>Agent: ユーザID・パスワード入力
        activate Agent
        Agent->>OP: ユーザID・パスワード送信
        activate OP
        OP->>OP: 認証成功・SSOセッション生成
        OP-->>Agent: 認可コード返却・RPのトークン取得処理へリダイレクト
        deactivate OP
        Agent-->>RP: トークン取得処理要求（認可コード付き）
        activate RP
        RP->>OP: トークンリクエスト（認可コード付き）
        activate OP
        OP-->>RP: 各トークン返却（IDトークン、アクセストークン、リフレッシュトークン）
        deactivate OP
        RP->>RP: IDトークン検証
        RP->>OP: UserInfoエンドポイントへアクセス（アクセストークン付き）
        activate OP
        OP-->>RP: ユーザ情報返却
        deactivate OP
        RP->>Session: 各トークン保存
        activate Session
        Session-->>RP: トークン保存完了
        deactivate Session 
        RP-->>Agent: 認証成功・ログイン成功ページへリダイレクト
        deactivate RP
        Agent->>RP: ログイン成功後の画面表示要求
        activate RP
        RP->>Session: ユーザ情報、トークン取得
        activate Session
        Session-->>RP: ユーザ情報、トークン返却
        deactivate Session
        RP->>RP: IDトークンのレルムロール等に基づくユーザ認可
        RP->>RP: ビジネスロジック実行
        activate RP
        RP->>RS: APIリクエスト(アクセストークン付き)
        activate RS
        alt 公開鍵での検証
            RS->>OP: 公開鍵取得
            activate OP
            OP-->>RS: 公開鍵返却
            deactivate OP
            RS->>RS: アクセストークン検証
        else イントロスペクションエンドポイントでの検証
            RS->>OP: イントロスペクションエンドポイントへアクセス（アクセストークン）
            activate OP
            OP-->>RS: イントロスペクション結果返却
            deactivate OP
        end
        Note right of RS: 有効期限切れの場合はリフレッシュトークンで再取得
        RS->>RS: API認可
        RS->>RS: ビジネスロジック実行
        RS->>RP: APIレスポンス
        deactivate RS
        deactivate RP
        RP-->>Agent: ログイン成功後の画面表示
        deactivate RP    
        Agent-->>User: ログイン成功ページ表示    
        deactivate Agent 
    ```

* RP起因のログアウト

    ```mermaid
    sequenceDiagram
        actor User as ユーザ
        participant Agent as User Agent(ブラウザ)
        participant RP as Relying Party(BFF)
        participant Session as セッション（キャッシュサービス等）    
        participant OP as OpenID Provider(Keycloak)
        participant RP2 as Relying Party(Other App)

        User->>Agent: ログアウト要求
        activate Agent
        Agent->>RP: ログアウト要求
        activate RP
        RP->>Session: セッション削除
        activate Session
        Session-->>RP: セッション削除完了
        deactivate Session
        RP-->>Agent: OPのエンドセッションエンドポイントへリダイレクト
        deactivate RP
        Agent-->>OP: エンドセッションエンドポイントへ処理要求
        activate OP
        OP-->>RP2: 別アプリへのバックチャネルログアウトエンドポイントへアクセス
        activate RP2
        RP2-->>OP: バックチャネルログアウト完了
        deactivate RP2
        OP->>OP: SSOセッション削除
        OP-->>Agent: RPのログアウト完了後画面へリダイレクト
        deactivate OP
        Agent-->>RP: RPのログアウト完了後画面表示要求
        activate RP    
        RP-->>Agent: RPのログアウト完了後画面表示
        deactivate RP
        Agent-->>User: RPのログアウト完了後画面表示
        deactivate Agent
    ```

* バックチャネルログアウト

    ```mermaid
    sequenceDiagram
        participant OP as OpenID Provider(Keycloak)
        participant RP as Relying Party(BFF)
        participant Session as セッション（キャッシュサービス等）            
        
        OP-->>RP: バックチャネルログアウト要求        
        activate RP
        Note right of RP: 他のアプリ側でログアウトされバックチャネルログアウト要求を受信した場合の処理
        RP->>Session: セッション削除
        activate Session
        Session-->>RP: セッション削除完了
        deactivate Session
        RP-->>OP: バックチャネルログアウト完了
        deactivate RP
    ```

### 1.5. CI/CD
* CodePipeline、CodeBuild、CodeDeployを使った、CI/CDに対応。
* CDは標準のローリングアップデートとBlueGreenデプロイメントの２つのリリース方式に対応している。（バッチAPは、ELB未使用のためローリングアップデートのみ対応）
    * ローリングアップデート

        ![ローリングアップデート](img/ecs-rolling-update.png)

    * BlueGreenデプロイメント

        ![BlueGreenデプロイメント](img/ecs-bluegreen-deployment.png)

> [!WARNING]
>    [2025年7月](https://aws.amazon.com/jp/blogs/news/accelerate-safe-software-releases-with-new-built-in-blue-green-deployments-in-amazon-ecs/)よりECSの組み込みのBlueGreenデプロイメントが利用できるようになったが、本サンプルでは、CodeDeployを使った従来のBlueGreenデプロイメントのままとしている。  
>    今後、対応を検討。

### 1.6. 性能・拡張性対策
* APの拡張性:オートスケーリング
    * 平均CPU使用率のターゲット追跡スケーリングポリシーによる例に対応している。

        ![オートスケーリング](img/autoscaling.png)

* DBの拡張性:Auroraのリードレプリカ活用
    * オンライン処理方式のAPについてのDBアクセスのソフトウェアフレームワーク機能と連動し、読み取り専用のトランザクション（Springの@TransactionalのreadOnly属性がtrue）の処理では、動的にDB接続を切り替え、Aurora Serverless v2 for Postgresのリーダーエンドポイントに接続するようになっている。
    * これにより、Auroraのリードレプリカを活用することで、拡張性の高い構成を実現している。

        ![リードレプリカ活用](img/aurora-read-replica.png)

### 1.7. 環境依存パラメータの外部管理化
* Systems Manager Parameter Store、Secrets Managerの利用
    * APの環境依存パラメータに関してSystems Manager Parameter Store、DBやBasic認証の認証情報に関してSecrets Managerを使って、アプリケーションの設定情報を外部化している。
    * Spring Cloud for AWSの機能を使って、ECSのタスク定義の環境変数に値を設定することなく、直接APが値を取得し、Spring Bootのプロパティ管理と統合された形で利用できるようになっている。    

        ![パラメータ外部化](img/ssmparam_scretsmaanger.png)

### 1.8. オブザーバビリティ（定量的可視化）
* ログの転送
    * awslogsドライバを使ったCloudWatch Logsへのログ転送とFireLens+Fluent Bitによるログ転送に対応。
    * Firelensの場合はFirelensをサイドカーコンテナとして配置する必要がある。

        ![ログドライバ](img/logdriver.png)

* APメトリクスのCloudWatchメトリクスの転送・モニタリング
    * Spring Cloud for AWSの機能を使って、Spring Actuatorで取得できるJVM等のAPのメトリクスをCloudWatchメトリクスと統合して転送できるようになっている。

        ![CloudWatchメトリクス統合](img/cloudwatch-metrics.png)

    * CloudWatchメトリクスに転送されるAPメトリクスの例として、JVMのヒープメモリ使用量を本機能で転送される`jvm.memory.used.value`カスタムメトリクス(area=heap, idでグループ化)で可視化した例

        * クラシックメトリクス
        ![JVMヒープメモリ使用量](img/cloudwatch-metrics-graph.png)

        * Query Studio
        ![JVMヒープメモリ使用量](img/cloudwatch-metrics-graph2.png)


* クラウドサービスのメトリックスのモニタリング
    * CloudWatch Container Insightsは有効化し、各メトリックスを可視化。

* X-Rayによる分散トレーシング・可視化
    * ADOT（AWS Distro for OpenTelemetry）を使って、X-RayによりアプリケーションやAWSサービス間の処理の流れをトレースし、可視化に対応。
    * ADOT Collectorをサイドカーコンテナとして配置。
        * ~~ADOTの場合、X-Rayのトレース情報だけでなく、StatsDのメトリックスもCloudWatchへ転送される。~~
        * この例では、ADOTのデフォルトではCloudWatchに転送されるメトリックスについては不要として、エージェントおよびコレクタで転送を無効化している。また、ログについても同様にエージェントの転送を無効化している。
            * エージェント（[参考1](https://opentelemetry.io/docs/languages/java/configuration/#properties-general)、[参考2](https://opentelemetry.io/docs/languages/java/configuration/#properties-exporters)）
                * OTEL_PROPERGATORSをxrayに設定（DockerFile側に設定）
                * OTEL_LOGS_EXPORTER環境変数をnoneに設定
                * OTEL_METRICS_EXPORTER環境変数をnoneに設定
            * コレクタ
                * --config=/etc/ecs/ecs-xray.yamlの設定

        ![X-Ray](img/xray.png)

    * X-Rayによる可視化
    
        ![X-Ray可視化](img/xray-visualization.png)

## 2. 事前準備
### 2.1. AWS CLIのインストール
* AWS CLIのインストール
    * [AWS CLIのインストール](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)を参照し、AWS CLIをインストールする。

### 2.2. S3バケットの作成
* 以下の目的に利用するS3バケットを用意しておく。1つでも、目的ごとで別々に３つ用意してもよい。
    * CodePipeline、CodeBuildのArtifact用、キャッシュ用のS3バケット
    * BFFアプリケーション、バッチアプリケーションでファイルを連携するためのS3バケット
    * （FireLensを利用する場合）ログ出力のS3バケット
* 後続の手順で、バケット名を変更するパラメータがあるところで指定する

### 2.3. CloudFormationのコマンド実行方法の理解
* 以降で、AWS CLIのコマンドを使用して、CloudFormationでAWSリソースを作成していく。
* ここでは、aws cloudformation create-stackコマンドを使っているが、deployコマンド等、使う場合は適宜コマンドを読み替えて実行すること
    * 詳細は[（参考）CloudFormationコマンド文法メモ](#参考cloudformationコマンド文法メモ)を参照

## 3. IAM構築
### 3.1. IAMの作成
* BackendアプリケーションがRDBアクセス版の場合
```sh
aws cloudformation validate-template --template-body file://cfn-iam.yaml
aws cloudformation create-stack --stack-name ECS-IAM-Stack --template-body file://cfn-iam.yaml --capabilities CAPABILITY_IAM
```
* BackendアプリケーションがDynamoDBアクセス版の場合
```sh
aws cloudformation validate-template --template-body file://cfn-iam.yaml
aws cloudformation create-stack --stack-name ECS-IAM-Stack --template-body file://cfn-iam.yaml --capabilities CAPABILITY_IAM --parameters ParameterKey=BackendCodeCommitRepositoryName,ParameterValue=sample-backend-dynamodb
```

* CodePipeline、CodeBuildのArtifact用、キャッシュ用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=ArtifactS3BucketName,ParameterValue=(バケット名)」
    * 「--parameters ParameterKey=CacheS3Location,ParameterValue=(パス名)」
    
* TBD:　IAMポリシーの記載は精査中

## 4. CI環境構築
### 4.1. アプリケーションのCodeCommit環境
* 以下のSpringBootAPのプロジェクトを以下のリポジトリ名でCodeCommitに格納する
    * sample-bff
        * BFFのAP
        * Githubに同名の資材があるので、これをCodeCommitに格納する
            * [sample-bff](https://github.com/mysd33/sample-bff)
    * sample-backend（またはsample-backend-dynamodb）
        * BackendのAP
        * RDBアクセス版は、sample-backendというリポジトリに資材は格納
        * DynamoDBアクセス版は、sample-backend-dynamodbというリポジトリに資材は格納
        * Githubに同名の資材があるので、いずれかをCodeCommitに格納する
            * [sample-backend](https://github.com/mysd33/sample-backend)
            * [sample-backend-dynamodb](https://github.com/mysd33/sample-backend-dynamodb)
    * sample-batch
        * SQSを介したディレード、純バッチ処理方式（メッセージ連携）の非同期バッチAP
        * Githubに同名の資材があるので、これをCodeCommitに格納する
            * [sample-batch](https://github.com/mysd33/sample-batch)
    * sample-schedulelaunch
        * SQSによる純バッチ処理方式（メッセージ連携）のスケジュールバッチ起動AP
        * Githubに同名の資材があるので、これをCodeCommitに格納する
            * [sample-schedulelaunch](https://github.com/mysd33/sample-schedulelaunch)
    * sample-batch-jobflow
        * StepFunctionsで実行される純バッチ処理方式（ジョブフロー連携）のコマンドラインバッチAP
        * Githubに同名の資材があるので、これをCodeCommitに格納する
            * [sample-batch-jobflow](https://github.com/mysd33/sample-batch-jobflow)

### 4.2. ECRの作成
```sh
aws cloudformation validate-template --template-body file://cfn-ecr.yaml
aws cloudformation create-stack --stack-name ECR-Stack --template-body file://cfn-ecr.yaml
```

* 5つのSpringBootAP用のリポジトリと、ADOT Collector用のリポジトリ、ログ転送にFireLens利用時の各AP向けFluentBit用のリポジトリが作成される。

### 4.3. CodeBuildのプロジェクト作成
* BFFアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-codebuild-bff.yaml
aws cloudformation create-stack --stack-name BFF-CodeBuild-Stack --template-body file://cfn-codebuild-bff.yaml
```

* Backendアプリケーション
    * RDBアクセス版の場合
    ```sh
    aws cloudformation validate-template --template-body file://cfn-codebuild-backend.yaml
    aws cloudformation create-stack --stack-name Backend-CodeBuild-Stack --template-body file://cfn-codebuild-backend.yaml
    ```

    * DynamoDBアクセス版の場合
        * パラメータ「RepositoryName」に「sample-backend-dynamodb」を指定する
    ```sh
    aws cloudformation validate-template --template-body file://cfn-codebuild-backend.yaml
    aws cloudformation create-stack --stack-name Backend-CodeBuild-Stack --template-body file://cfn-codebuild-backend.yaml --parameters ParameterKey=RepositoryName,ParameterValue=sample-backend-dynamodb
    ```

* バッチアプリケーション（メッセージ連携）
```sh
aws cloudformation validate-template --template-body file://cfn-codebuild-batch.yaml
aws cloudformation create-stack --stack-name Batch-CodeBuild-Stack --template-body file://cfn-codebuild-batch.yaml
```

* スケジュールバッチ起動用アプリケーション（メッセージ連携バッチ向け）
```sh
aws cloudformation validate-template --template-body file://cfn-codebuild-schedulelaunch.yaml
aws cloudformation create-stack --stack-name ScheduleLaunch-CodeBuild-Stack --template-body file://cfn-codebuild-schedulelaunch.yaml
```

* バッチアプリケーション（ジョブフロー連携）
```sh
aws cloudformation validate-template --template-body file://cfn-codebuild-batch-jobflow.yaml
aws cloudformation create-stack --stack-name BatchJobflow-CodeBuild-Stack --template-body file://cfn-codebuild-batch-jobflow.yaml
```

* Artifact用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=ArtifactS3BucketName,ParameterValue=(バケット名)」

* 取得したMavenリポジトリをS3にキャッシュする。キャッシュ用のS3のパス（バケット名/プレフィックス）を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=CacheS3Location,ParameterValue=(パス名)」

* 本当は、CloudFormationテンプレートのCodeBuildのSourceTypeをCodePipelineにするが、いったんDockerイメージ作成して動作確認したいので、今はCodeCommitになっている。動いてはいるので保留。


### 4.4. ECRへアプリケーションの最初のDockerイメージをプッシュ
* 4つのCodeBuildプロジェクトが作成されるので、それぞれビルド実行し、ECRにDockerイメージをプッシュさせる。


### 4.5. ADOT CollectorのDockerイメージプッシュ
* ADOTでX-Rayを利用し分散トレーシングおよび可視化を実施するため、Public GalleryにあるADOT Collectorのイメージをいったん、自分のECRに持ってきてpush

* 以下、コマンドを実行
```sh
set AWS_ACCOUNT_ID=(アカウントID)
set AWS_REGION=(リージョン)　#例: set AWS_REGION=ap-northeast-1
aws ecr get-login-password --region %AWS_REGION% | docker login --username AWS --password-stdin %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com
```
```sh
docker pull public.ecr.aws/aws-observability/aws-otel-collector:latest
docker tag public.ecr.aws/aws-observability/aws-otel-collector %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/aws-otel-collector:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/aws-otel-collector:latest
```

> [!NOTE]
> ECRへpushする際以下のような、メッセージが出ることがあるが、docker pullだと自分の環境のプラットフォームに合ったイメージがpullされるためである。  
> ```
> i Info → Not all multiplatform-content is present and only the available single-platform image was pushed  
>         sha256:40a7eb9bfa58871d5d6dbdfcb146bc9d7eb4f149b42bd653809cd5b980af0cc4 -> sha256:9c48339d505aa6813be79a2ac3dc03fbc3d151aab1784a0a4cdbd10674991679  
> ```
> 本サンプルでは、異なるCPUアーキテクチャでの動作環境構築を実施していないため、特に問題はないが、
> mulit-archのイメージをECRにpushする場合には、docker buildxやskopeo等を使ってコピーする方法がある。
>

### 4.6. （FireLens利用時のみ）Fluent BitのDockerイメージプッシュ
* firelensフォルダにある「extra-for-backend.conf」、「extra-for-backend.conf」の設定ファイル中の「bucket」をログ出力用のS3バケット名に変える。
* ログ転送にFireLensを利用する場合、サイドカーコンテナで使用するFluent BitのDockerイメージをビルドし、ECRにイメージをプッシュする。
* 以下、コマンドを実行
```sh
cd firelens

docker build -t fluent-bit-bff -f DockerFileForBff .
docker tag fluent-bit-bff:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-bff:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-bff:latest
```
```sh
docker build -t fluent-bit-backend -f DockerFileForBackend .
docker tag fluent-bit-backend:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-backend:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-backend:latest
```
```sh
docker build -t fluent-bit-batch -f DockerFileForBatch .
docker tag fluent-bit-batch:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-batch:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-batch:latest
```
```sh
docker build -t fluent-bit-schedulelaunch -f DockerFileForScheduleLaunch .
docker tag fluent-bit-schedulelaunch:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-schedulelaunch:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-schedulelaunch:latest
```
```sh
docker build -t fluent-bit-batch-jobflow -f DockerFileForBatchJobflow .
docker tag fluent-bit-batch-jobflow:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-batch-jobflow:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/fluent-bit-batch-jobflow:latest
cd ..
```


## 5. ネットワーク環境構築
### 5.1. VPCおよびサブネット、Publicサブネット向けInternetGateway等の作成

```sh
aws cloudformation validate-template --template-body file://cfn-vpc.yaml
aws cloudformation create-stack --stack-name ECS-VPC-Stack --template-body file://cfn-vpc.yaml
```

### 5.2. Security Groupの作成

```sh
aws cloudformation validate-template --template-body file://cfn-sg.yaml
aws cloudformation create-stack --stack-name ECS-SG-Stack --template-body file://cfn-sg.yaml
```

* 必要に応じて、端末の接続元IPアドレス等のパラメータを指定
    * 「--parameters ParameterKey=TerminalCidrIP,ParameterValue=X.X.X.X/X」

### 5.3. VPC Endpointの作成とプライベートサブネットのルートテーブル更新

```sh
aws cloudformation validate-template --template-body file://cfn-vpe.yaml
aws cloudformation create-stack --stack-name ECS-VPE-Stack --template-body file://cfn-vpe.yaml
```

### 5.4. NAT Gatewayの作成とプライベートサブネットのルートテーブル更新

* 本手順では、AWSの各サービスへのアクセスを極力VPC Endpoint経由で行うようにしている。
* しかしながら、OIDC（Keycloak）を利用するにあたって、Privateサブネット上のECSのコンテナから、PublicなALBのアドレスにアクセスするために、NAT Gatewayの作成が必要になる。
    * VPC Endpointのエンドポイント数分の時間単位課金でコストがかかることから、どうせNAT Gatewayを作成する必要があるのであれば、コスト最小化だけを考えて、NAT Gatewayだけ作成して、VPC Endpointを作成しないで動作確認するという考えもある。

```sh
aws cloudformation validate-template --template-body file://cfn-ngw.yaml
aws cloudformation create-stack --stack-name ECS-NATGW-Stack --template-body file://cfn-ngw.yaml
```

## 6. キャッシュサーバ環境構築
### 6.1. ElastiCache for Valkey(Redis互換)のクラスタ作成
* BFFのAP(sample-bff)ではHTTPセッションを扱うがスケールイン/アウトにも対応できるようセッションを外部化し管理するために、ElasticCache for Valkey（クラスタモード無効）を作成する。
    * 作成にしばらく時間がかかる。
    * RedisのKeyspace-Notificationを有効化して、キーの有効期限切れ（セッションタイムアウト）の検知ができるようにするため、パラメータグループに「notify-keyspace-events: gxE」指定
        * https://aws.amazon.com/jp/premiumsupport/knowledge-center/elasticache-redis-keyspace-notifications/
```sh
aws cloudformation validate-template --template-body file://cfn-ecache-valkey.yaml
aws cloudformation create-stack --stack-name ECS-ECACHE-Stack --template-body file://cfn-ecache-valkey.yaml
```

> [!NOTE]
> Redis7.4からのライセンスがクラウドベンダによる商用サービスを制限するものに変更されるため、AWSは、ElastiCacheで、RedisをフォークしたValkeyのサポートを開始しており、Redisよりも価格面、性能面でもメリットがありそうなので、Valkeyを利用するように変更した。
> https://aws.amazon.com/jp/blogs/news/amazon-elasticache-and-amazon-memorydb-announce-support-for-valkey/
> https://zenn.dev/ktny/articles/9ccd18cd19c26d
> https://ca-srg.dev/6d99a5ff263346cbaebec589ee744db1

## 7. シークレット作成
### 7.1. Secrets Managerの作成
* Auroraの認証情報やBasic認証の認証情報をSecretsManagerに作成する。
```sh
aws cloudformation validate-template --template-body file://cfn-secrets.yaml
aws cloudformation create-stack --stack-name ECS-SM-Stack --template-body file://cfn-secrets.yaml --parameters ParameterKey=AuroraDBUsername,ParameterValue=postgres
```

* 後で利用するため、SecretsManagerが生成したAuroraの認証情報を確認しておく
```sh
aws secretsmanager get-secret-value --secret-id /secrets/database-secrets
```

## 8. RDB環境構築
### 8.1. Aurora Serverless v2 for PostgreSQLのクラスタの作成
* 各サンプルAPではRDBでデータ管理するため、Aurora Serverless v2 for PostgreSQLを作成する。  
    * 作成にしばらく時間がかかる。（20分程度）
    * 最小0ACUで、[自動一時停止機能](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)を有効化にすることでコストを抑えるようにしている。

* [Keycloakが対応しているAurora PostgreSQLのバージョン](https://www.keycloak.org/server/db#_supported_databases)は17.xまでのため、postgresql17をインストールするようにしている

```sh
aws cloudformation validate-template --template-body file://cfn-rds-aurora.yaml
aws cloudformation create-stack --stack-name ECS-Aurora-Stack --template-body file://cfn-rds-aurora.yaml
```

## 9. SQS環境構築
### 9.1. SQSの作成
```sh
aws cloudformation validate-template --template-body file://cfn-sqs.yaml
aws cloudformation create-stack --stack-name ECS-SQS-Stack --template-body file://cfn-sqs.yaml
```

## 10. DynamoDB環境構築
### 10.1. DynamoDBのホテルテーブル作成
```sh
aws cloudformation validate-template --template-body file://cfn-dynamodb.yaml
aws cloudformation create-stack --stack-name ECS-DYNAMODB-Stack --template-body file://cfn-dynamodb.yaml
```

## 11. AP用のロードバランサ環境構築
### 11.1. ALBの作成
* ECSの前方で動作するALBとデフォルトのTarget Group等を作成
    * （ローリングアップデートの場合）パラメータTargateGroupAttributesに「deregistration_delay.timeout_seconds」を「60」で設定し、ローリングアップデートの時間を短縮する工夫している。
    * 実機確認し設定しているが、AP起動が遅くヘルスチェックに失敗する場合には、パラメータ「HealthCheckIntervalSeconds」の値を長く調整するとよい。
        * ECSのServiceのパラメータ「HealthCheckGracePeriodSeconds」の値を長くしてヘルスチェックの猶予時間を調整するだけだと、なぜか、ALBのヘルスチェックが失敗するためか、1度複数タスクが起動してしまうため。
```sh
aws cloudformation validate-template --template-body file://cfn-alb.yaml
aws cloudformation create-stack --stack-name ECS-ALB-Stack --template-body file://cfn-alb.yaml
```
* BlueGreenデプロイメントの場合のみ以下実行し、2つ目（Green環境）用のTarget Groupを作成
    * （ローリングアップデートの場合）パラメータTargateGroupAttributesに「deregistration_delay.timeout_seconds」を「60」で設定し、ローリングアップデートの時間を短縮する工夫している。
    * 実機確認し設定しているが、AP起動が遅くヘルスチェックに失敗する場合には、パラメータ「HealthCheckIntervalSeconds」の値を長く調整するとよい。
        * ECSのServiceのパラメータ「HealthCheckGracePeriodSeconds」の値を長くしてヘルスチェックの猶予時間を調整するだけだと、なぜか、ALBのヘルスチェックが失敗するためか、1度複数タスクが起動してしまうため。    
```sh
aws cloudformation validate-template --template-body file://cfn-tg-bg.yaml
aws cloudformation create-stack --stack-name ECS-TG-BG-Stack --template-body file://cfn-tg-bg.yaml
```

* ~~手順削除：ListenerRuleを使ったTargetGroupの設定~~
~~aws cloudformation validate-template --template-body file://cfn-tg.yaml~~
~~aws cloudformation create-stack --stack-name ECS-TG-Stack --template-body file://cfn-tg.yaml~~

## 12. Bastionの構築

### 12.1. BastionのEC2作成
* VPCのパブリックサブネット上にBastionのEC2を起動
    
    ```sh
    aws cloudformation validate-template --template-body file://cfn-bastion-ec2.yaml
    aws cloudformation create-stack --stack-name Demo-Bastion-Stack --template-body file://cfn-bastion-ec2.yaml
    ```

* 必要に応じてキーペア名等のパラメータを指定
    * 「--parameters ParameterKey=KeyPairName,ParameterValue=myKeyPair」

* System Manager Session Managerを使ってBastionのEC2に接続できる。

### 12.2. psqlのインストール
* BastionからpsqlでAuroraにアクセスしたい場合、以下参考に、Bastionにpsqlをインストールするとよい
    * https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html#CHAP_GettingStarted.Connecting.PostgreSQL

* Bastionに接続後、以下のコマンドを実行

```sh
sudo dnf update -y

# Keycloakが対応しているAurora PostgreSQLのバージョンは17.xまでのため、postgresql17をインストール
sudo dnf install postgresql17 -y

# 最新だと18まで対応しているので、Keycloakを使わないならcfn-rds-aurora.yamlの設定でpostgresql18を使用し、以下の通り18をインストールしてもよい
#sudo dnf install postgresql18 -y


#DBに接続    
psql -h (Auroraのクラスタエンドポイント) -U postgres -d testdb    
# CloudFormationの「ECS-Aurora-Stack」スタックの出力「RDSClusterEndpointAddress」の値を参照
# パスワードは、SecretsManagerの「Demo-SM-Secrets」の「password」の値を参照し入力
```


### 12.3. redis-Cli（またはvalkey-cli）のインストール
* Bastionからredis-cliでElastiCacheにアクセスしたい場合、以下参考に、redis-cliをインストールして接続するとよい
    * https://docs.aws.amazon.com/ja_jp/AmazonElastiCache/latest/dg/set-up.html#Download-and-install-cli

    ```sh
    sudo yum install redis6 -y

    redis6-cli -h (ElastiCacheのEndpoint) --tls
    # CloudFormationの「ECS-ECACHE-Stack」スタックの出力「ElastiCachePrimaryEndPoint」

    > keys *  
    ```

* valkey-cliを使用したい場合は、以下を参考に、valkey-cliをインストールして接続するとよい
    * https://aws.amazon.com/jp/blogs/news/get-started-with-amazon-elasticache-for-valkey/

    ```sh
    sudo yum install gcc jemalloc-devel openssl-devel tcl tcl-devel -y 
    cd ~
    wget https://github.com/valkey-io/valkey/archive/refs/tags/7.2.7.tar.gz
    tar xvzf 7.2.7.tar.gz 
    cd valkey-7.2.7/ 
    sudo make BUILD_TLS=yes install

    valkey-cli -h (ElastiCacheのEndpoint) --tls
    ```

## 13. OIDCプロバイダの環境構築
### 13.1. Keycloak DockerイメージのビルドとECRへのプッシュ

* 以前の手順で、未実行の場合であれば、コマンドを実行

```sh
set AWS_ACCOUNT_ID=(アカウントID)
set AWS_REGION=(リージョン)　#例: set AWS_REGION=ap-northeast-1
aws ecr get-login-password --region %AWS_REGION% | docker login --username AWS --password-stdin %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com
```

* keycloakディレクトリに移動して、DockerイメージをビルドしECRにプッシュ

```sh
cd keycloak
docker build -t keycloak-sample .
docker tag keycloak-sample:latest %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/keycloak-sample:latest
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/keycloak-sample:latest
cd ..
```

### 13.2. Keycloak用のDBの作成
* BastionへSystem Manager Session Managerなどを使って接続
* Aurora上にKeycloak用のDBを作成する場合の例

```sh
psql -h (Auroraのクラスタエンドポイント) -U postgres -d testdb
# CloudFormationの「ECS-Aurora-Stack」スタックの出力「RDSClusterEndpointAddress」の値を参照
# パスワードは、SecretsManagerの「Demo-SM-Secrets」の「password」の値を参照し入力

# Keycloak用のDBを作成
CREATE DATABASE keycloak;
# Keycloak用のDBに接続確認
\c keycloak
\q
```


### 13.3. Keycloak用のALB、ECSクラスタ、タスク定義、サービスの構築

```sh
aws cloudformation validate-template --template-body file://cfn-ecs-keycloak.yaml
aws cloudformation create-stack --stack-name ECS-Keycloak-Stack --template-body file://cfn-ecs-keycloak.yaml
```

### 13.4. Keycloakの設定
> [!NOTE]
> レルム作成時に[設定ファイル](keycloak/keycloak-demo-realm.json)からインポートするため、ほとんどの設定手順が省略できる。
> 省略できるものは取り消し線にしている。

* Keycloakの管理コンソールにアクセスする。
    * http://(<KeycloakのALBのDNS名>)
        * CloudFormationの「ECS-KEYCLOAK-Stack」スタックの出力「PublicALBForKeycloakUrl」の値を参照
    * 管理者のユーザ名、パスワードを設定する。
        * ユーザ名: admin
        * パスワード: admin
            * CloudFormationで作成した上記の管理者ユーザは一時的な管理者ユーザであるため、継続的に利用する場合は、恒久的な管理者ユーザを作成し、一時的な管理者ユーザを削除する。

* レルムを作成
    * 左のメニューの「Manage realms」をクリックし、「Create realm」をクリックして新しいレルムを作成する。
        * Resource file: `keycloak/keycloak-demo-realm.json`
            * [レルムdemoの設定ファイル(keycloak/keycloak-demo-realm.json)](keycloak/keycloak-demo-realm.json)の内容をインポートする。
        * ~~Realm name: `demo`~~
    * ~~レルムがdemoに切り替わったら、左のメニューの「Realm settings」をクリックし、「Display name」を設定する。~~
        * ~~Display name: `サンプルシステム`~~
    * ~~日本語メッセージ化~~
        * ~~左のメニューの「Realm settings」をクリックし、「Localization」タブを選択する。~~
        * ~~「Internationalization Enabled」をONにし、「Supported Locales」に`japanese`を追加する。~~
        * ~~これにより、ログイン画面のメッセージが日本語化される。~~
* ~~ユーザを作成~~
    * ~~左のメニューの「Users」をクリックし、「Create new user」をクリックして新しいユーザを作成する。~~
        * ~~Username: `yamadatr`~~
        * ~~Email: `yamada@xxx.co.jp`~~
        * ~~First Name: `太郎`~~
        * ~~Last Name: `山田`~~    
    * ~~Credentialsタブをクリックし、「Set password」をクリックしてパスワードを設定する。~~    
        * ~~Password: `password`~~
        * ~~Password Confirmation: `password`~~
        * ~~Temporary: Off~~
    * ~~もう一度、「Create new user」をクリックして新しいユーザを作成する。~~
        * ~~Username: `tamuraichr`~~
        * ~~Email: `tamura@xxx.co.jp`~~
        * ~~First Name: `一郎`~~
        * ~~Last Name: `田村`~~
    * ~~Credentialsタブをクリックし、「Set password」をクリックしてパスワードを設定する。 ~~
        * ~~Password: `password`~~
        * ~~Password Confirmation: `password`~~
        * ~~Temporary: Off~~
* ~~グループの設定~~
    * ~~左のメニューの「Groups」をクリックし、「Create group」をクリックして新しいグループを作成する。~~
        * ~~Group Name: `admin`~~
        * ~~Description: 管理者グループ~~
    * ~~Membersタブをクリックし、「Add member」をクリックし、作成したユーザをグループに割り当てる。~~
        * ~~adminグループに、ユーザ`yamadatr`を割り当てる。~~
    * ~~もう一度、「Create group」をクリックして新しいグループを作成する。
        * ~~Group Name: `general`~~
        * ~~Description: 一般ユーザグループ~~
    * ~~Membersタブをクリックし、「Add member」をクリックし、作成したユーザをグループに割り当てる。~~
        * ~~generalグループに、ユーザ`tamuraichr`を割り当てる。~~
* ~~ロールの設定~~
    * ~~左のメニューの「Realm roles」をクリックし、「Create Role」をクリックして新しいロールを作成する。~~
        * ~~Role Name: `ADMIN`~~
        * ~~Description: 管理者ロール~~
    * ~~もう一度、「Create Role」をクリックして新しいロールを作成する。~~
        * ~~Role Name: `GENERAL`~~
        * ~~Description: 一般ユーザロール~~
    * ~~グループにロールを割り当てる~~
        * ~~左のメニューの「Groups」をクリックし、作成した`admin`グループをクリックする。~~
        * ~~「Role Mappings」タブをクリックし、「Assign role」から「Realm Roles」を選択し、グループに`ADMIN`ロールを割り当てる。~~
        * ~~同様に、作成した`general`グループにも`GENERAL`ロールを割り当てる。~~
* BFFアプリケーションのクライアントの設定を~~作成~~更新
    * 左のメニューの「Clients」をクリックし、`sample-bff-oidc`を選択する。
    * ~~左のメニューの「Clients」をクリックし、「Create client」をクリックして新しいクライアントを作成する。~~
    * 「Settings」タブで必要な設定を行う。
        * ~~Client Type: `OpenID Connect`~~
        * ~~Client ID: `sample-bff-oidc`~~
        * ~~Name: `sample-bff`~~
        * ~~Client authentication: `On`~~
        * ~~Authentication flow: `Standard flow`にチェック（デフォルトのまま）~~        
        * ~~Require PKCE: `On`~~
        * Root URL: `http://(BFFのALBのDNS名)/`
        * Home URL: `http://(BFFのALBのDNS名)/`
            * CloudFormationの「ECS-ALB-Stack」スタックの出力「PublicALBDNS」の値を参照
        * Valid Redirect URIs: `http://(BFFのALBのDNS名)/login/oauth2/code/keycloak`
            * Spring Security OAuth2.0 ClientのデフォルトのリダイレクトエンドポイントのURIは、`/login/oauth2/code/{registrationId}`
        * Valid post logout redirect URIs: `http://(BFFのALBのDNS名)/`
        * Admin URL: `http://(BFFのALBのDNS名)/`
    * ~~作成した~~クライアントの設定画面で、「Credentials」タブをクリックし、クライアントシークレットを確認する。
        * インポートしたときのシークレットの値であるため、Regenerateをクリックして新しいクライアントシークレットを生成する。
* ~~ログイン成功後の同意画面の表示を有効化~~
    * ~~「Settings」タブの「Login Settings」セクションで以下の設定~~
        * ~~Consent Required: `On`~~
* バックチャネルログアウトの設定
    * 「Settings」タブの「Logout Settings」セクションで以下の設定
        * ~~Front channel logout: `Off`~~
        * Backchannel Logout URL: `http://(BFFのALBのDNS名)/logout/connect/back-channel/keycloak`
            * CloudFormationの「ECS-ALB-Stack」スタックの出力「PublicALBDNS」の値を参照
            * Spring Security OAuth2.0 ClientのデフォルトのバックチャネルログアウトエンドポイントのURIは、`/logout/connect/back-channel/{registrationId}`
* ~~IDトークン等のクレームにロールを追加する設定~~
    * ~~左のメニューで「Clients」をクリックし、`sample-bff-oidc`を選択~~
    * ~~「Client scopes」タブで、`sample-bff-oidc-dedicated`を選択、「Configure a new mapper」で、「User Realm Role」を選択し、ロールをマッピングする。~~
    * ~~Name: `realm roles`~~
    * ~~Token Claim Name: `realm_access.roles`~~
    * ~~Add to ID token: `On`、Add to access token: `On`、Add to userinfo: `On`、Add to token introspection: `On`にチェックする。（デフォルトのまま）~~
* Backendアプリケーションのクライアントの設定を~~作成~~確認
    * ~~Introspection エンドポイントを利用して、アクセストークンの検証を行うため、Backendアプリケーションのクライアントを作成する。~~
    * ~~左のメニューの「Clients」をクリックし、「Create client」をクリックして新しいクライアントを作成する。~~
        * ~~Client Type: `OpenID Connect`~~
        * ~~Client ID: `sample-backend-oidc`~~
        * ~~Name: `sample-backend`~~
        * ~~Client authentication: `On`~~
        * ~~Authentication flow: 全てチェックを外す~~
    * 作成したクライアントの設定画面で、「Credentials」タブをクリックし、クライアントシークレットを確認する。
        * インポートしたときのシークレットの値であるため、Regenerateをクリックして新しいクライアントシークレットを生成する。        
* ~~スコープの追加~~
    * ~~バックエンドのTodo APIへのアクセスを許可するためのスコープ`todo`を追加する。~~
        * ~~左のメニューの「Client scopes」をクリックし、「Create client scope」をクリックして新しいクライアントスコープを作成する。~~
            * ~~Name: `todo`~~
            * ~~Include in token scope: `On`~~
        * ~~左のメニューの「Clients」をクリックし、`sample-bff-oidc`を選択~~
        * ~~「Client scopes」タブをクリックし、「Add client scope」をクリックして、作成したクライアントスコープ`todo`を、Assign type 「Optional」に追加する。~~
    * ~~Introspectionエンドポイントアクセス時のaudクレームの検証が通るように設定~~
        * ~~左のメニューの「Client scopes」をクリックし、`todo`を選択~~
        * ~~「Mappers」タブをクリックし、「Configure a new mapper」をクリックして「Audience」を選択し、新しいマッパーを作成する。        ~~
            * ~~Name: `todo-audience`~~
            * ~~Included Client Audience: `sample-backend-oidc`~~
            * ~~Add to access token: `On`、Add to token introspection: `On`にチェックする。（デフォルトのまま）~~
* ~~（任意）Keycloakで多要素認証の設定~~
    * ~~左のメニューの「Manage realms」をクリックし、「demo」を選択する。~~
    * ~~左のメニューの「Realm settings」をクリックし、「Login」タブを選択する。~~
    * ~~「Login screen customization」の「User registration」をONにする。~~
    * ~~OTPによる多要素認証の場合は、以下の設定を行う。~~
        * ~~左のメニューの「Authentication」をクリックする~~
        * ~~「Required Actions」タブを選択し、「Configure OTP」の「Set as default」をONにする。~~
            * ~~これにより、新規ユーザ登録時に必ずOTPによる多要素認証が必須となる。~~
                * ~~既存のユーザは反映されないため、[Keycloakのアカウント管理コンソール](http://localhost:8180/realms/demo)からログインし、[Account Security - Signing In（アカウントセキュリティ-サインイン）](http://localhost:8180/realms/demo/account/account-security/signing-in) からOTPの設定を行う必要がある。~~
        * ~~[Keycloakのアカウント管理コンソール](http://localhost:8180/realms/demo)から新規ユーザを登録する。~~
            * ~~モバイルオーセンティケーターのセットアップを行うQRコードの画面が出て、ユーザはそれを使用してOTPの設定を行う。~~
    * ~~OTPによるパスキー認証を有効化する場合は、以下の設定を行う。~~
        * ~~左のメニューの「Authentication」をクリックする。~~
        * ~~「Policies」タブを選択し、「WebAuthn Passwordless Policy」を選択する。~~
        * ~~「PassKeys - Enable PassKeys」をONにする。「Password Mediation」を適切なものにする。（例えば、パスキーでログインするボタンを表示するのみであれば「None」にする）~~ 
            * ~~これにより、ログイン画面表示時にパスキーによる認証も可能となる。~~
        * ~~「Required Actions」タブを選択し、「WebAuthn Register Passwordless」の「Set as default」をONにする。~~
            * ~~この場合は、「Configure OTP」の「Set as default」をOffにする。~~
            * ~~既存のユーザは反映されないため、[Keycloakのアカウント管理コンソール](http://localhost:8180/realms/demo)からログインし、[Account Security - Signing In（アカウントセキュリティ-サインイン）](http://localhost:8180/realms/demo/account/account-security/signing-in) からPasswordless（パスワードレス）- PassKey（パスキー）の設定を行う必要がある。~~
        * ~~なお、ユーザ登録時にパスワードを設定しないようにする場合には以下の設定も行う。~~
            * ~~左のメニューの「Authentication」をクリックする~~
            * ~~「Flows」タブを選択し、「registration」の右側の三点リーダーをクリックし「Duplicate」を選択する。~~
            * ~~複製したフローの名前を任意の名前に変更する（例: `passkey for registration`）。~~
            * ~~複製したフローを編集し、「Password Validation」を削除する。これにより、ユーザ登録時にパスワードの入力項目がなくなる。~~

### 13.5. GitHubの設定
* GitHubアカウントを作成
* GitHubのOAuth Appを作成
    * GitHubのOAuth2.0認証システムを使用するため、[GitHubのDevelopper settingのページ](https://github.com/settings/developers)で、「New OAuth App」をクリックして、アプリを追加する。
        * Application name:任意の文字列
            * 例: `demo`
        * Home Page URL: `http://(BFFのALBのDNS名)`
        * Authorization callback URL: `http://(BFFのALBのDNS名)/login/oauth2/code/github`

* クライアントシークレットを生成
    * Client secretsの「Generate a new client secret」をクリックして、クライアントシークレットを生成する。

### 13.6. Googleの設定
* Googleアカウントを作成
* [Google API Console](https://console.developers.google.com/)で、「OAuth同意画面」を作成。
* Google API ConsoleのOAuth同意画面の[クライアント](https://console.cloud.google.com/auth/clients)のメニューを選択し、OAuth 2.0 クライアント IDの画面「＋クライアントを作成」から「OAuth 2.0 クライアントID」を作成
    * アプリケーションの種類: ウェブアプリケーション
    * 名前:任意の文字列
    * 承認済みのリダイレクトURI: http://(BFFのALBのDNS名)/login/oauth2/code/google

### 13.7. Secrets Manager環境構築
* Keycloak、GitHub、GoogleのクライアントシークレットをSecrets Managerに追加する

```sh
# Keycloak, GitHub, GoogleのクライアントIDとシークレットを設定(XXXXのところは、各自入力)
set KEYCLOAK_RP_CLIENT_ID=sample-bff-oidc
set KEYCLOAK_RP_CLIENT_SECRET=XXXX
set KEYCLOAK_RS_CLIENT_ID=sample-backend-oidc
set KEYCLOAK_RS_CLIENT_SECRET=XXXX
set GITHUB_CLIENT_ID=XXXX
set GITHUB_CLIENT_SECRET=XXXX
set GOOGLE_CLIENT_ID=XXXX
set GOOGLE_CLIENT_SECRET=XXXX
```

```sh
aws cloudformation validate-template --template-body file://cfn-secrets-oidc.yaml
aws cloudformation create-stack --stack-name ECS-SECRETS-OIDC-Stack --template-body file://cfn-secrets-oidc.yaml --parameters ParameterKey=KeycloakRPClientId,ParameterValue=%KEYCLOAK_RP_CLIENT_ID% ParameterKey=KeycloakRPClientSecret,ParameterValue=%KEYCLOAK_RP_CLIENT_SECRET% ParameterKey=KeycloakRSClientId,ParameterValue=%KEYCLOAK_RS_CLIENT_ID% ParameterKey=KeycloakRSClientSecret,ParameterValue=%KEYCLOAK_RS_CLIENT_SECRET% ParameterKey=GitHubClientId,ParameterValue=%GITHUB_CLIENT_ID% ParameterKey=GitHubClientSecret,ParameterValue=%GITHUB_CLIENT_SECRET% ParameterKey=GoogleClientId,ParameterValue=%GOOGLE_CLIENT_ID% ParameterKey=GoogleClientSecret,ParameterValue=%GOOGLE_CLIENT_SECRET%
```

## 14. パラメータストア環境構築
### 14.1. Systems Manager Parameter Storeの作成

```sh
aws cloudformation validate-template --template-body file://cfn-ssm-param.yaml
aws cloudformation create-stack --stack-name ECS-SSM-PARAM-Stack --template-body file://cfn-ssm-param.yaml
```

* AP内のデータ保存用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=AppDataS3BucketName,ParameterValue=(バケット名)」


## 15. コンテナ環境構築
### 15.1. ECSクラスタの作成
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-cluster.yaml
aws cloudformation create-stack --stack-name ECS-CLUSTER-Stack --template-body file://cfn-ecs-cluster.yaml
```

### 15.2. ECSタスク定義の作成
#### 15.2.1. ログ転送先がCloud Watch Logs（awslogsドライバ）の場合
* awslogsドライバのタスク定義を作成
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-task.yaml
aws cloudformation create-stack --stack-name ECS-TASK-Stack --template-body file://cfn-ecs-task.yaml
```

#### 15.2.2. カスタムログルーティング（FireLens + Fluent Bit）の場合
* awsfirelensドライバのタスク定義を作成
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-task-firelens.yaml
aws cloudformation create-stack --stack-name ECS-TASK-Stack --template-body file://cfn-ecs-task-firelens.yaml
```

### 15.3. ECSサービスの実行
#### 15.3.1. ローリングアップデートの場合
* ローリングアップデートの場合は以下を実行
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-service.yaml
aws cloudformation create-stack --stack-name ECS-SERVICE-Stack --template-body file://cfn-ecs-service.yaml
```
* パラメータMinimumHealthyPercentを0%にしてローリングアップデートの時間を短縮する工夫をしている
* 実機確認し設定しているが、AP起動が遅くヘルスチェックに失敗する場合には、パラメータ「HealthCheckGracePeriodSeconds」の値を長くしてヘルスチェックの猶予時間を調整するとよい。

#### 15.3.2. BlueGreenデプロイメントの場合
* BlueGreenデプロイメントの場合は以下のパラメータを指定して起動
    * バッチAPについては、ローリングアップデート

```sh
aws cloudformation validate-template --template-body file://cfn-ecs-service.yaml
aws cloudformation create-stack --stack-name ECS-SERVICE-Stack --template-body file://cfn-ecs-service.yaml --parameters ParameterKey=DeployType,ParameterValue=CODE_DEPLOY
```

* 実機確認し設定しているが、AP起動が遅くヘルスチェックに失敗する場合には、パラメータ「HealthCheckGracePeriodSeconds」の値を長くしてヘルスチェックの猶予時間を調整するとよい。

### 15.4. スケジュール起動でのバッチ処理ECS Taskの起動
* スタックが作成されると、EventBridge Schedulerにより1分ごとにスケジュールバッチ起動用アプリケーションのコンテナが起動する
    * サンプルAPの仕様上、スケジュール経過後次々に実行されバッチ起動するごとに登録データが増えていくので、動作確認できたらスタック削除するとよい。
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-scheduleevent.yaml
aws cloudformation create-stack --stack-name ECS-SCHEDULE-EVENT-Stack --template-body file://cfn-ecs-scheduleevent.yaml
```

### 15.5. ジョブフローでのバッチ処理の起動
#### 15.5.1. AWS Batchのジョブ定義等の作成
##### 15.5.1.1. ログ転送先がCloud Watch Logs（awslogsドライバ）の場合
* awslogsドライバでのジョブ定義を作成

```sh
aws cloudformation validate-template --template-body file://cfn-awsbatch.yaml
aws cloudformation create-stack --stack-name AWS-BATCH-Stack --template-body file://cfn-awsbatch.yaml
```

##### 15.5.1.2. カスタムログルーティング（FireLens + Fluent Bit）の場合
* awsfirelensドライバのタスク定義を作成

```sh
aws cloudformation validate-template --template-body file://cfn-awsbatch-firelens.yaml
aws cloudformation create-stack --stack-name AWS-BATCH-Stack --template-body file://cfn-awsbatch-firelens.yaml
```

#### 15.5.2. StepFunctionsのステートマシンの作成

* CloudFormation内で参照するStep Functionsのステートマシン定義ファイル（asl.yaml）を、S3にアップロードしあらかじめ格納しておく
    * `(バケット名)/sfn`配下に配置することとする
    * 最後のあとかたづけの際には、バケット内のファイルを削除する必要がある
  
    ```sh
    #sfnフォルダ配下のファイルをすべてアップロードする場合
    aws s3 cp sfn/ s3://(バケット名)/sfn/ --recursive

    #例
    # aws s3 cp sfn/ s3://mysd33bucket123/sfn/ --recursive
    ```

* CloudFormationでステートマシンを作成
    * バケット名を変更する場合に、パラメータで、ステートマシン定義ファイルのS3のバケット名を指定する

    ```sh
    aws cloudformation validate-template --template-body file://cfn-sfn.yaml
    aws cloudformation create-stack --stack-name SFN-Stack --template-body file://cfn-sfn.yaml
    ```

    * ステートマシン定義ファイル格納先のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
        * 「--parameters ParameterKey=StateMachineDefinitionS3BucketName,ParameterValue=(バケット名)」    

    * ステートマシン定義ファイル格納先パスを変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
        * 「--parameters ParameterKey=StateMachineDefinitionS3Prefix,ParameterValue=(パス)」

> [!NOTE]
> S3のバージョンニングを有効化して、`DefinitionS3Location/Version`を指定することで、S3上にアップロードしたステートマシン定義の変更を検知できるように実装できるが、サンプルは簡単のためそこまで実施していない。
> 

* ステートマシンの手動起動
    * この時点でマネージドコンソールからのステートマシンが可能なので、正常に動作することを確認しておくとよい
        * 動作させるためには、状態の入力として`executionId`を指定する必要がある。適当な文字列を指定すればよい。
        * 例）`{"executionId":"1"}`

### 15.6. EventBridge Schedulerによるステートマシンのスケジュール起動
* サンプルAPの仕様上、スケジュール経過後次々に実行されるので、動作確認できたらスタック削除するとよい。
```sh
aws cloudformation validate-template --template-body file://cfn-sfn-scheduleevent.yaml
aws cloudformation create-stack --stack-name SFN-SCHEDULE-Stack --template-body file://cfn-sfn-scheduleevent.yaml
```
 

### 15.7. APの実行確認
* Backend APの確認
* マネージドコンソールからBastionのEC2にセッションマネージャで接続し、以下のコマンドを「curl http://(Private ALBのDNS名)/api/v1/todos」を入力するとバックエンドサービスAPのJSONレスポンスが返却
    * CloudFormationの「ECS-SERVICE-Stack」スタックの出力「BackendServiceURI」のURLを参照

* BFFアプリケーションの確認
    * ブラウザで「http://(Public ALBのDNS名)」を入力しフロントエンドAPの画面が表示される
        * CloudFormationの「ECS-SERVICE-Stack」スタックの出力「FrontendWebAppServiceURI」のURLを参照
    * アプリケーションの操作方法は「sample-bff」のリポジトリのREADME.mdを参照

    * OIDCを使った外部のIDプロバイダによる認証も確認できる。
        * 詳細は、`sample-bff`のリポジトリの[README.md](https://github.com/mysd33/sample-bff#7-oidc%E8%AA%8D%E8%A8%BC%E8%AA%8D%E5%8F%AF)を参照
        * トップ画面から「外部のIDプロバイダでログイン」をクリックして、OIDC認証を行うことができる。
        * Keycloakの場合にバックチャネルログアウトの挙動を試したい場合は、ブラウザの別タブで、`http://（Keycloakのホスト名）/realms/demo/account`にアクセスする。右上のユーザ名をクリックし「Sign out」を実行する。
* バッチアプリケーションの確認
    * ディレード処理については、BFFアプリケーションの「Todo一括登録」を操作することで、バッチアプリケーションのジョブjob003が実行される。
        * アプリケーションの操作方法は「sample-batch」のリポジトリのREADME.mdを参照
    * 純バッチ処理については、スケジュールバッチ起動用アプリケーションが定期実行され、sample-batchのジョブが実行される。
        * 1分毎にイベントが起動し、アプリケーションが実行され、スケジュール定義SB_001をもとにジョブjob001が起動する。

* APログの確認
    * うまく動作しない場合、APログ等にエラーが出ていないか確認するとよい
    * awslogsドライバの場合は、Cloud Watch Logの以下のロググループ
        * /ecs/logs/Demo-backend-ecs-group
        * /ecs/logs/Demo-bff-ecs-group
        * /ecs/logs/Demo-batch-ecs-group
        * /ecs/logs/Demo-schedulelaunch-ecs-group        
    * FireLens+FluentBitの場合は、以下にログ出力
        * Cloud Watch Log
            * AP
                * /ecs/logs/fluentbit-backend-group
                * /ecs/logs/fluentbit-bff-group
                * /ecs/logs/fluentbit-batch-group
                * /ecs/logs/fluentbit-schedulelaunch-group                
            * FluentBit（サイドカー側のコンテナ）
                * /ecs/logs/fluentbit-backend-sidecar
                * /ecs/logs/fluentbit-bff-sidecar
                * /ecs/logs/fluentbit-batch-sidecar
                * /ecs/logs/fluentbit-schedulelaunch-sidecar
        * S3
            * (ログ出力用のバケット)/fluent-bit-logs/

* Auroraの確認
    * BastionからAuroraのDBに接続    
    
    ```sh
    psql -h (Auroraのクラスタエンドポイント) -U postgres -d testdb    
    # CloudFormationの「ECS-Aurora-Stack」スタックの出力「RDSClusterEndpointAddress」の値を参照
    # パスワードは、SecretsManagerの「Demo-SM-Secrets」の「password」の値を参照し入力
    ```

    ```sql
    # テーブルの内容を確認
    select * from m_user;
    select * from todo;  
    ```

* ElastiCacheの確認
    * BastionからElastiCacheのRedisに接続
    ```sh
    redis6-cli -h (ElastiCacheのEndpoint) --tls
    # CloudFormationの「ECS-ECACHE-Stack」スタックの出力「ElastiCachePrimaryEndPoint」    

    # セッション作成により、Redisのキーがあることを確認
    > keys * 
    ```

* DynamoDBの確認
    * マネージドコンソールからDynamoDBのテーブルをスキャンするとよい
    * AWS CLIを使用してDynamoDBのTodoテーブルをスキャンすることも可能

        ```sh
        aws dynamodb scan --table-name Todo（テーブル名）
        ```

### 15.8. Application AutoScalingの設定
* 以下のコマンドで、ターゲット追跡スケーリングポリシーでオートスケーリング設定
```sh
aws cloudformation validate-template --template-body file://cfn-ecs-autoscaling.yaml
aws cloudformation create-stack --stack-name ECS-AutoScaling-Stack --template-body file://cfn-ecs-autoscaling.yaml
```

* BastionのEC2から、ApacheBench (ab) ユーティリティを使用して、ロードバランサーに短期間に大量のHTTPリクエストを送信
    * abコマンドのインストール
    ```sh
    sudo yum install httpd-tools
    ```
    * 以下のいずれかのabコマンドを実行
    ```sh
    ab -n 1000000 -c 1000 http://(Private ALBのDNS名)/api/v1/todos/
    ```
    ```sh
    ab -n 1000000 -c 1000 http://(Public ALBのDNS名)/login
    ```
* うまくCPU使用率75%以上にならない場合は、abコマンドのパラメータを調整するか、cfn-autoscaling.yamlのCPUUtilizationの値を下げて調整する
* 対象のECSサービスに関するCPU使用率に関するCloudWatchアラームが出ていることを確認
* 対象のECSサービスがスケールアウトされ、1タスク追加され2タスクになっていることを確認
* abコマンドが終了し、しばらくたつと、対象のECSサービスがスケールインされ、1タスクに戻っていることを確認

## 16. CD環境構築（ローリングアップデートの場合）
* ローリングアップデートの場合は、以下のコマンドを実行
### 16.1. ローリングアップデート対応のCodePipelineの作成
* BFFアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-codepipeline-bff.yaml
aws cloudformation create-stack --stack-name Bff-CodePipeline-Stack --template-body file://cfn-codepipeline-bff.yaml
```

* Backendアプリケーション
    * RDBアクセス版の場合
    ```sh
    aws cloudformation validate-template --template-body file://cfn-codepipeline-backend.yaml
    aws cloudformation create-stack --stack-name Backend-CodePipeline-Stack --template-body file://cfn-codepipeline-backend.yaml
    ```

    * DynamoDBアクセス版の場合
        * パラメータ「RepositoryName」に「sample-backend-dynamodb」を指定する    
    ```sh
    aws cloudformation validate-template --template-body file://cfn-codepipeline-backend.yaml
    aws cloudformation create-stack --stack-name Backend-CodePipeline-Stack --template-body file://cfn-codepipeline-backend.yaml --parameters ParameterKey=RepositoryName,ParameterValue=sample-backend-dynamodb
    ```

* Batchアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-codepipeline-batch.yaml
aws cloudformation create-stack --stack-name Batch-CodePipeline-Stack --template-body file://cfn-codepipeline-batch.yaml
```

* Artifact用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=ArtifactS3BucketName,ParameterValue=(バケット名)」
### 16.2. CodePipelineの確認
* CodePipelineの作成後、パイプラインが自動実行されるので、デプロイ成功することを確認する

### 16.3. ソースコードの変更
* 何らかのソースコードの変更を加えて、CodeCommitにプッシュする
* CodePipelineのパイプラインが実行され、新しいAPがデプロイされることを確認する

## 17. CD環境構築（BlueGreenデプロイメントの場合）
* BlueGreenデプロイメントの場合は、以下のコマンドを実行
### 17.1. CodeDeployの作成
* BFFアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-bff-codedeploy.yaml
aws cloudformation create-stack --stack-name Bff-CodeDeploy-Stack --template-body file://cfn-bff-codedeploy.yaml
```

* Backendアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-backend-codedeploy.yaml
aws cloudformation create-stack --stack-name Backend-CodeDeploy-Stack --template-body file://cfn-backend-codedeploy.yaml
```

* Artifact用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=ArtifactS3BucketName,ParameterValue=(バケット名)」  
* 現状、テンプレート内の「DeploymentConfigName」が線形リリース（「CodeDeployDefault.ECSLinear10PercentEvery1Minutes」）になっているが、一度に切り替えたい場合は、通常のBlueGreenデプロイメント（CodeDeployDefault.ECSAllAtOnce）に変えるとよい。    

### 17.2. BlueGreenデプロイメント対応のCodePipelineの作成

* BFFアプリケーション
```sh
aws cloudformation validate-template --template-body file://cfn-bff-codepipeline-bg.yaml
aws cloudformation create-stack --stack-name Bff-CodePipeline-BG-Stack --template-body file://cfn-bff-codepipeline-bg.yaml
```

* Backendアプリケーション
    * RDBアクセス版の場合
    ```sh
    aws cloudformation validate-template --template-body file://cfn-backend-codepipeline-bg.yaml
    aws cloudformation create-stack --stack-name Backend-CodePipeline-BG-Stack --template-body file://cfn-backend-codepipeline-bg.yaml
    ```

    * DynamoDBアクセス版の場合
        * パラメータ「RepositoryName」に「sample-backend-dynamodb」を指定する
    ```sh
    aws cloudformation validate-template --template-body file://cfn-backend-codepipeline-bg.yaml
    aws cloudformation create-stack --stack-name Backend-CodePipeline-BG-Stack --template-body file://cfn-backend-codepipeline-bg.yaml --parameters ParameterKey=RepositoryName,ParameterValue=sample-backend-dynamodb
    ```

* Batchアプリケーション
    * BatchアプリケーションはBlueGreenデプロイメント未対応のため、ローリングアップデート
```sh
aws cloudformation validate-template --template-body file://cfn-codepipeline-batch.yaml
aws cloudformation create-stack --stack-name Batch-CodePipeline-Stack --template-body file://cfn-codepipeline-batch.yaml
```    

* Artifact用のS3バケット名を変えるには、それぞれのcfnスタック作成時のコマンドでパラメータを指定する
    * 「--parameters ParameterKey=ArtifactS3BucketName,ParameterValue=(バケット名)」
### 17.3. CodePipelineの確認
* CodePipelineの作成後、パイプラインが自動実行されるので、デプロイ成功することを確認する
### 17.4. ソースコードの変更
* 何らかのソースコードの変更を加えて、CodeCommitにプッシュする
* CodePipelineのパイプラインが実行され、新しいAPがデプロイされることを確認する

## 18. AWSリソースの削除

```sh
aws cloudformation delete-stack --stack-name Batch-CodePipeline-Stack
aws cloudformation delete-stack --stack-name Backend-CodePipeline-Stack
aws cloudformation delete-stack --stack-name Bff-CodePipeline-Stack
aws cloudformation delete-stack --stack-name Backend-CodeDeploy-Stack
aws cloudformation delete-stack --stack-name Bff-CodeDeploy-Stack

aws cloudformation delete-stack --stack-name Demo-Bastion-Stack

aws cloudformation delete-stack --stack-name SFN-SCHEDULE-Stack
aws cloudformation delete-stack --stack-name SFN-Stack
aws cloudformation delete-stack --stack-name AWS-BATCH-Stack

aws cloudformation delete-stack --stack-name ECS-SCHEDULE-EVENT-Stack

aws cloudformation delete-stack --stack-name ECS-AutoScaling-Stack
aws cloudformation delete-stack --stack-name ECS-SERVICE-Stack
aws cloudformation delete-stack --stack-name ECS-TASK-Stack
aws cloudformation delete-stack --stack-name ECS-CLUSTER-Stack
aws cloudformation delete-stack --stack-name ECS-SSM-PARAM-Stack
aws cloudformation delete-stack --stack-name ECS-SECRETS-OIDC-Stack
aws cloudformation delete-stack --stack-name ECS-Keycloak-Stack

aws cloudformation delete-stack --stack-name ECS-TG-BG-Stack
aws cloudformation delete-stack --stack-name ECS-ALB-Stack
aws cloudformation delete-stack --stack-name ECS-DYNAMODB-Stack
aws cloudformation delete-stack --stack-name ECS-SQS-Stack
aws cloudformation delete-stack --stack-name ECS-Aurora-Stack
aws cloudformation delete-stack --stack-name ECS-SM-Stack
aws cloudformation delete-stack --stack-name ECS-ECACHE-Stack
aws cloudformation delete-stack --stack-name ECS-NATGW-Stack
aws cloudformation delete-stack --stack-name ECS-VPE-Stack 
aws cloudformation delete-stack --stack-name ECS-SG-Stack
aws cloudformation delete-stack --stack-name ECS-VPC-Stack

aws cloudformation delete-stack --stack-name BatchJobflow-CodeBuild-Stack
aws cloudformation delete-stack --stack-name ScheduleLaunch-CodeBuild-Stack
aws cloudformation delete-stack --stack-name Batch-CodeBuild-Stack
aws cloudformation delete-stack --stack-name Backend-CodeBuild-Stack
aws cloudformation delete-stack --stack-name BFF-CodeBuild-Stack

aws cloudformation delete-stack --stack-name ECS-IAM-Stack

# ECRのリポジトリ内のイメージを全て削除後、コマンド実行
aws cloudformation delete-stack --stack-name ECR-Stack

```

## 19. （参考）CloudFormationコマンド文法メモ
* スタックの新規作成
```sh
aws cloudformation create-stack --stack-name myteststack --template-body file://cfn-ec2.yaml
```
* スタックの新規作成(削除保護設定あり)
```sh
aws cloudformation create-stack --stack-name myteststack --enable-termination-protection --template-body file://cfn-ec2.yaml
```
* スタックの更新
```sh
aws cloudformation update-stack --stack-name myteststack --template-body file://cfn-vpc.yaml
```
* スタックのデプロイ（チェンジセット作成しデプロイ）
```sh
aws cloudformation deploy --stack-name myteststack --template-file cfn-vpc.yaml
```
* テンプレートの検証
```sh
aws cloudformation validate-template --template-body file://cfn-vpc.yaml
```
* スタックの削除保護設定解除
```sh
aws cloudformation update-termination-protection --stack-name myteststack --no-enable-termination-protection
```
* スタックの削除
```sh
aws cloudformation delete-stack --stack-name myteststack
```
* IAMロールのスタックの場合 --capabilities CAPABILITY_IAM（またはCAPABILITY_NAMED_IAM）つける
```sh
aws cloudformation create-stack --stack-name my-iamgroup-stack --template-body file://cfn-iamgroup.yaml --capabilities CAPABILITY_IAM
```
