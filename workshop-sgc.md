author: Songmu
summary: SGC GitHub Copilot ワークショップ
id: github-copilot-workshop
categories: AI, Development
environments: Web
status: Published

# SGC GitHub Copilot ワークショップ

## ワークショップについて
Duration: 5

GitHub Copilotワークショップへようこそ！このワークショップでは、GitHub Copilotを使って、アプリケーションの設計・計画から実装・テスト、Pull Requestでのレビューまでを体験します。
GitHub Copilot Chat は Chat 体験を通じて AI との対話を行うことができます。 ぜひ、このワークショップを通じて GitHub Copilot の使い方を学んでみましょう。

![GitHub Copilot Logo](github-copilot-workshop/img/octocat_copilot.png)

### 本日のゴール
- GitHub Copilotの各種機能を理解する
- エージェントモードを使って、新規にアプリケーションを開発する

### 前提条件
- GitHub Copilotのライセンスがあること
- GitHubアカウントを持っていること

## プロジェクトのセットアップ
Duration: 15

このワークショップでは、以下のGitHub上のテンプレートリポジトリを使用します：

<https://github.com/Songmu-lab/2026-Github-Copilot-Workshop-Go>

### ステップ1: テンプレートからリポジトリを作成する

まず、上記のテンプレートリポジトリをブラウザで開き、そこから自分のリポジトリを作成します：

1. テンプレートリポジトリ（<https://github.com/Songmu-lab/2026-Github-Copilot-Workshop-Go>）をブラウザで開く
2. 右上の **Use this template** ボタンをクリックし、**Create a new repository** を選択

![Use this template ボタンをクリック](https://i.gyazo.com/bc084e956c20d85060a995582edaf515.png)

3. リポジトリ作成画面で、**Owner** に講師から案内された Organization を選び、**Repository name** に `workshop-{あなたのユーザー名}` と入力して **Create repository** ボタンをクリック（例: `workshop-johndoe`）

![Create repository ボタンをクリック](https://i.gyazo.com/9c6a2913bb74d51d8803bcb16b0d0246.png)

テンプレートからの作成が完了すると、新しいリポジトリが作成されます。

### ステップ2: 開発環境のセットアップ

作成したリポジトリを使って、GitHub Codespacesで開発環境を準備します：

1. 作成したリポジトリのページにアクセス
2. 緑色の **Code** ボタンをクリック
3. **Codespaces** タブを選択
4. **Create codespace on main** をクリック

![](https://i.gyazo.com/dfd6b4e72034f444c1a2e57e0f2c9a9d.png)

![Codespaces Setup](github-copilot-workshop/img/github-codespaces.png)

## ポモドーロタイマーを作ってみよう
Duration: 5

Codespacesで開発環境を準備できたら、ここからAgentモードを使って実際にアプリケーションを開発してみましょう。

今回のハンズオンでは、ポモドーロタイマーアプリケーションを開発します。このアプリケーションは、作業時間と休憩時間を設定し、タイマーを管理する機能を持っています。

以下のようなUIを持つアプリケーションを作成することを目指します。

![ポモドーロタイマーUI](github-copilot-workshop/img/8e24c2d7e6a91e1b.png)


今回はWebアプリケーションとして、`pomodoro/` ディレクトリ配下に実装していきます。サーバーサイドはGoで実装するため、`main.go` が配置されています。

### プロジェクトの概要
ポモドーロテクニック用のWebタイマーアプリケーションを作成します。

### 必要な機能
- 25分の作業タイマー
- 5分の休憩タイマー
- タイマーの開始・停止・リセット
- 進捗表示と統計機能
- ブラウザ通知とサウンド通知
- レスポンシブなWebUI

> aside positive
> **ポモドーロタイマーとは？**: ポモドーロ・テクニックは、1980年代にフランチェスコ・シリロによって考案された時間管理術です。「25分の作業 + 5分の休憩」を1セット（＝1ポモドーロ）とし、これを繰り返すことで集中力を維持しながら効率的に作業を進める手法です。詳しくは [Wikipedia: ポモドーロ・テクニック](https://ja.wikipedia.org/wiki/%E3%83%9D%E3%83%A2%E3%83%89%E3%83%BC%E3%83%AD%E3%83%BB%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF) をご覧ください。


## Copilot Chatの環境設定
Duration: 5

まず、いきなり実装を始めるのではなく、どういった方針・設計で進めるかをCopilotに相談してみましょう。まずチャットで相談するために、Copilot Chatの環境を確認しましょう。

### ハーネスをCopilotハーネスに設定する

チャットウィンドウの左下のハーネス選択から、"Copilot" ハーネスを選択します。Copilotハーネスは最新のGitHub Copilot機能を利用するためのハーネスです。

![](https://i.gyazo.com/04c8b8b3fb8f3316900246324903fc09.png)

### Agentの動作モード

Agentの動作モードには、"Interactive", "Plan", "Autopilot" の3つのモードがあり、デフォルトではInteractiveモードで、今回はまずそれを選択して下さい。

![](https://i.gyazo.com/fd8d2bd0dc8e9dcb1fcc1af2af78a356.png)

動作モードとは別に、ファイル変更やコマンド実行の確認方式を決めるPermission Levelを設定しましょう。ここでは、**Assisted permissions** を選択してください。これはファイル変更やコマンド実行の前に、Copilotが常に確認を求める Manual permissionsとは違い、それらの操作に前にCopilotが事前に判断し、必要に応じてユーザーに確認を求める設定です。これは、判断疲れによる見過ごしを防ぐためにCopilotが「アシスト」してくれる設定です。

![](https://i.gyazo.com/bd04a90af97db798eb22194b8146d604.png)


また、LLMの選択については今回は自動的に適したモデルを選択するCopilot Fusionで進めていきます。Copilot Fusionは、タスクの内容や複雑さに応じて、最適なモデルが自動的に選択されます。

![](https://i.gyazo.com/72636a3e5b0449644fda7d0abe4e4e06.png)


> aside positive
>    **Planモード**: 今回のように方針や設計を相談する際にはPlanモードも有効です。Planモードはファイルの変更を一切行わず、ユーザーがCopilotと相談しながら、実装プランを作成します。複雑なタスクを分解し、Agentが順序立てて実装するための計画を立案してくれます。今回は方針をファイルに都度記録しながら進めるため、Interactiveモードで進めていきますが、Planモードもぜひ試してみてください。

## ポモドーロタイマーの設計を考える
Duration: 10

### 設計の相談

今回のようにUIを持ったWebアプリケーションを作成するにあたっては、UIイメージの画像をCopilotにコンテキストとして渡して理解してもらいましょう。

前ページのUIイメージはリポジトリの `pomodoro/pomodoro.png` に保存されています。チャット欄の `Add Context` をクリックし、「Files & Folders...」を選択します。そして、UIイメージの画像を選択しましょう。

![](https://gyazo.com/b0cb1598d3e7a26b7e32fcce64604330.png)

![](https://gyazo.com/152fb1991079217936a7e884d9ed3d9c.png)

選択ができたら、Chatボックス内にそのファイル名がコンテキスト情報として表示されます。

![](https://gyazo.com/bdee6eb63301c6128f41638eeebd2663.png)

> aside positive
> **他のコンテキスト追加方法**: コンテキスト追加ボタン以外に、ファイルをチャットにドラッグ&ドロップしたり、`#` プレフィクスをつけてファイル名をチャット入力したりすることでもコンテキストを追加できます。

その上で、次のプロンプトを入力してみましょう。

```
このプロジェクトでポモドーロタイマーのWebアプリを作成する予定です。添付の画像はそのアプリのUIモックです。Goのnet/httpとHTML/CSS/JavaScriptを使用してこのアプリを作成するにあたって、どのような設計で進めるべきか、アーキテクチャの提案をしてください。
```

すると、推奨のWebアプリケーションアーキテクチャを提案してくれます。

このアーキテクチャに対して、もっとこうした方が良いという点や考慮不足の点があれば、それを指摘してみましょう。例えば次のような指摘です。

```
ユニットテストのしやすさという点を考慮して、今のアーキテクチャにもし改善や追加が必要な点があればそれも書き出してください。
```

このやり取りを経て、アーキテクチャの設計が固まったら、一度その内容をファイルに保存してもらいましょう。そうすることで、別のチャットセッションを開いても、同じアーキテクチャの内容を参照することができます。

```
ここまでの会話でアーキテクチャについては固まったので、これまでの会話の内容を踏まえて、プロジェクトのルートにarchitecture.mdというファイルに、Webアプリケーションアーキテクチャ案をまとめてください。
```

> aside positive
> Copilot Chatでのやりとりに一区切りがついたら、新しい会話を始めることで、よりCopilotに対して明確な指示を与えることができます。新しい会話を始めるには、チャットウィンドウの上部にある「新しい会話」ボタンをクリックします。その際、今回のアーキテクチャの内容のように、今後のチャットでも参照したい内容は、今回のようにファイルに書き出して保存しておくと便利です。

## やることを洗い出そう
Duration: 5

ここまでで、UIモックとアーキテクチャの設計が固まりました。具体的にどのような機能を実装する必要があるかを検討していきましょう。これもCopilot Chatに相談してみます。その際、pomodoro.pngとarchitecture.mdを添付しましょう。

```
このポモドーロタイマーアプリケーションを作成するにあたって、実装する必要のある機能を洗い出してください。
```

![機能一覧の検討](github-copilot-workshop/img/8e24c2d7e6a91e1b.png)

![](https://i.gyazo.com/54e54ce81a47eb8d1978299c0a55c27f.png)

この内容もCopilotとのチャットを通して、改善していきましょう。内容が固まったら、アーキテクチャの時と同様にこの内容も `features.md` というファイルにまとめて保存しておきましょう。

```
ありがとうございます。その内容で良さそうなので、実装する必要のある機能一覧をfeatures.mdというファイルに書いてください。
```

では、ここから実装を始めるわけですが、Copilotを使いこなすコツとしては、一度に大きな機能を実装しようとするのではなく、まずは小さな機能から実装していくことです。これにより、Copilotが提案するコードの精度が上がり、よりスムーズに開発を進めることができます。

今回のアプリケーション開発を、どのような粒度で細分化して実装していくかについても、Copilotに相談してみましょう。ここでは、`pomodoro.png`、`architecture.md`、`features.md`を添付しましょう。

```
このポモドーロタイマーアプリケーションを段階的に実装していきたいと考えています。  
添付の画像とアーキテクチャ、機能一覧を踏まえて、どのような粒度で機能を実装していくべきか、段階的な実装計画を提案してください。
```

私が試したところ、6つのステップからなる計画を提案してくれました。この点についても、もっとこうしてほしいなどがあれば、Copilotに指摘してみましょう。そして、この内容を後で参照できるように `plan.md` として保存してください。保存を依頼するプロンプトは、ここでは例を示さず、みなさん自身で考えてみましょう。

## 実装しよう
Duration: 10

ここまでの準備が整ったので、いよいよ実装に取り掛かりましょう。前のステップで提案された実装計画に従って、段階的に機能を実装していきます。

### 1. ブランチの準備

実装を始める前に、作業用のブランチを作成しましょう。 `git switch -c feature/pomodoro` としても良いのですが、ここではCopilotに作ってもらいましょう。

```
実装を進めたいので、作業用のブランチを作成してください。ブランチ名は feature/pomodoro としてください。
```

Copilotがコマンドの実行前に許可を求めることがあります。確認が表示されたら内容を確認し、問題がなければ "Allow Once" をクリックします。

![](https://i.gyazo.com/66cf78019f429f49c6a3059018aa3ef5.png)

### 2. プロジェクト構成の準備

作成した設計と実装計画をもとに、ステップ1に進みます。`pomodoro.png`、`architecture.md`、`plan.md` を添付して、次のようにCopilotに指示してみましょう。

```
plan.mdのステップ1を実装してください。その際、すでにこのプロジェクトにあるファイルを別のディレクトリに移動する必要があれば、その作業も実行してください。もし追加で考慮が必要なことがあれば、私に質問してください。
```

すると、私のケースでは以下のように検討が必要な質問をしてきました。こういった場合には、必要な情報を提供しましょう。

![Copilotからの質問例](github-copilot-workshop/img/8254991301cd47cd.png)

その後、Copilotは、ステップ1の実装を行います。実装が完了したら、Copilotは自らの判断でプロジェクトのビルドを行い、エラーがないかを確認します。エラーが発生した場合は、そのエラーを解決するために追加で修正を行います。このような自律的な動作が、エージェントモードの特徴です。

実装が完了したら、以下の点を確認してみましょう：

1. **ディレクトリ構造**：推奨されたアーキテクチャに沿った構成になっているか
2. **基本ファイル**：必要な基本ファイル（`main.go`、HTML テンプレート、CSS ファイルなど）が作成されているか
3. **動作確認**：簡単な動作テストを行って、エラーが発生していないか

動作確認環境はCopilotが自動的に開こうとしてくれる場合もありますが、自動で起動されなかった場合は次のように聞いてみましょう。

```
ブラウザで動作確認したいです。
```

Copilotがlocalhostでアプリケーションを起動してくれます。この時、以下のようなダイアログが表示されるので「ブラウザーで開く」を選択して下さい。

![](https://i.gyazo.com/4aaa28ad98339785d715c95ada3ce288.png)

Codespaces環境ではPort Forwarding機能を使って自動的に動作確認のための一時的なURLを生成してくれます。エディタ下部のアンテナアイコンからForwardingの状況を確認できます。

![](https://i.gyazo.com/7ba099e6ded9d393a99484a940a6491f.png)


以下が、私の場合のステップ1の実装結果です。この段階でどのようなアプリケーションになっているかは人によって異なるでしょう。

![](https://i.gyazo.com/50a901e09543567f8bb32512f3ee196b.png)

## テストを書こう
Duration: 5

このまま実装を続ける前に、実装した機能に対してユニットテストを書いておきましょう。ユニットテストを書くことで、後のステップでの変更が既存の機能に影響を与えないことを確認できます。

もし前ページの段階でユニットテストも実装されている場合は、このページは読み飛ばしてください。

### テストの実装

次のようなプロンプトを実行してみましょう。

```
現在の実装に対して、ユニットテストを充実させ、実行してください。  
バックエンドとフロントエンド両方作成してください。  
テストに失敗した場合は、そのエラーを解決するために必要な修正も行ってください。
```

すると、Copilotがユニットテストのコードを記述して実行・修正までおこなってくれます。Default Approvalsでは、`go test`などのコマンドを実行する前に確認が表示されることがあります。テストでエラーが発生した場合、エージェントは原因を調べて修正を提案・実施します。

## 残りの機能をAutopilotで実装しよう
Duration: 10

残りの機能も同様にステップごとに進めて行けば良いわけですが、残りを一気に実装してみましょう。

ここからは、長いタスクを自律的に進めるAutopilotモードを使います。Autopilotモードは、Copilotがファイルの作成・編集やコマンドの実行を、都度の確認なしで進めてくれます。


チャット欄の動作モードを **Autopilot** に変更してください。Autopilotを選択できない場合は、組織の設定で制限されている可能性があるため、講師に確認してください。

![](https://i.gyazo.com/e30a9d89e618dc6473bb1470a2d95ce3.png)

また、Permission levelも **Allow all** に変更してください。これにより、Copilotがファイルの変更やコマンドの実行を確認なしで進められます。

![](https://i.gyazo.com/9e98f5cec8b97f8d6dac699038fc03b5.png)

有効化の確認や警告が表示された場合は、内容を確認してから進めてください。

![](https://i.gyazo.com/90c7a168d07d9031a5a797062bb09a83.png)

設定が終わったら、次のように指示してみましょう。

```
plan.mdのステップ2以降の内容をすべて実装してください。
各ステップでは実装と共にテストコードも作成し、動作を確認した上で次のステップに進んでください。
```

うまく設定できてれば、Copilotが自律的に実装を進めてくれます。この実装は10分程度かそれ以上かかると予想されるので、休憩してコーヒーでも飲んで待ちましょう。

![](https://gyazo.com/5a871bc14583b392b8c5d08ec25a5ff0.png)

> aside negative
> Autopilotは強力な機能ですが、ファイルの変更やコマンドの実行を都度確認せずに進めることがあり、意図しない変更やコマンド実行のリスクがあります。Codespaces上でも、共有リポジトリへの変更などの影響を考慮し、指示する範囲を明確にして、完了後は差分や実行結果を確認してください。
> また、与えた計画の内容が不十分だと期待する実装が得られません。それどころか、堂々巡りになってしまっていつまでも実装が完了せず、無駄にAIクレジットを消費してしまう可能性もあります。
> Autopilotを使用する際には、プロンプトの内容や計画の内容を十分に吟味してから指示を出すことが重要です。

## \[コラム\] Copilotを使いこなすコツ
Duration: 5

さて、CopilotがAutopilotで実装を進めている間に、いくつか役に立つであろうポイントをここでは紹介します。

### UIに対して指示をしたい場合

UI上の特定の要素に対して指示を出したい場合は、UIのスクリーンショットをCopilotにアップロードすることで、その要素を認識させることができます。その際、スクリーンショットの上に特に指摘したい箇所を丸で囲むなり、矢印を引くなりして、どの要素に対して指示を出したいのかを明確にすると良いでしょう。

または、現状のスクリーンショットと、期待するスクリーンショットを2枚アップロードすることで、その差分を確認してもらい、期待するUIにできるだけ近づくように指示を出すこともできます。

### 毎回同じような指示を出している場合

プロンプトで頻繁に同じ指示を出している場合は、`AGENTS.md` に記載してCopilotに参照させることができます。このテンプレートには `AGENTS.md` がすでにあり、ポモドーロタイマー関連のファイルは `pomodoro/` 配下に置くことや、ドキュメントは日本語で書くことが定められています。まず内容を確認し、既存の指示は残したまま、必要な指示を追記してください。

例えば、`AGENTS.md` に次のようなプロジェクト固有の指示を追加できます。

```markdown
このプロジェクトは、ポモドーロタイマーをGoのnet/httpで実装するものです。

以下はプロジェクトの重要なファイルです。ユーザーの指示に対して、必要に応じてこれらのファイルを参照してください。
 - `pomodoro.png`: アプリケーションのUIモックです。
 - `architecture.md`: アプリケーションのアーキテクチャドキュメントです。
 - `features.md`: 実装する機能の一覧です。
 - `plan.md`: 段階的な実装計画です。
```

そのほかにも、プロジェクトをビルドするコマンドやテストを実行するコマンドなど、プロジェクトに特有のコマンドを記載しておくと、Copilotはそのコマンドを自動的に使用するようになります。

複数の作業で再利用する専門的な手順は、Agent Skillsとして分けてまとめることもできます。例えば `.agents/skills/<skill-name>/SKILL.md` に手順と利用する場面を書き、必要に応じてスクリプトなどを同じフォルダに置きます。`AGENTS.md` がプロジェクト全体の共通指示を記載するのに対し、Agent Skillsは対応する環境で、依頼内容に応じて読み込まれる手順です。詳しくは[GitHub CopilotのAgent Skillsドキュメント](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)を参照してください。

### なかなか実装が進まなかったり、バグを解決できない場合

このような場合には、以下のアプローチを試してみましょう。

- デバッグ情報を出力するように指示し、その出力をCopilotに分析させる。
- 他のモデルを試してみる。

## コミットしてGitHubにPushしよう
Duration: 10

さて、後半は主にGitHub.com上のCopilot機能を使用していきます。まずは、作成したコードをGitリポジトリにコミットしてリモートブランチにPushしましょう。ここでは2つの方法を紹介します。

### 方法A: ターミナルでコマンドを使用

従来の方法として、ターミナルでGitコマンドを直接実行する方法です：

```
git add .
git commit -m "ポモドーロタイマー機能を追加"
git push origin feature/pomodoro
```

### 方法B: Copilotによるコミットの作成

エージェントモードでCopilotに直接指示してコミットとPushを行います。以下のプロンプトを実行してください：

```
機能の作成が完了したので、コードの差分をgitのステージングにあげてください。  
その後、適切なコミットメッセージでコミットし、リモートブランチに変更をPushしてください。
```


![](https://i.gyazo.com/c06821950daec456db42617d0cb071db.png)

#### 【オプション】MCP サーバーによる GitHub Issues の自動起票

実装計画のIssue化は実装前に行うと便利ですが、この演習では次の機能追加や改善の候補をIssueとして管理してみます。

> aside negative
>
> **注意**: GitHub MCP Serverはテンプレートの `.vscode/mcp.json` に設定済みです。Copilot Chatから利用できない場合は、このファイルを開き、`github-mcp-server` が未起動なら **Start** をクリックしてください。

```
このポモドーロタイマーに追加できる機能や改善案を3つ提案し、それぞれGitHub Issueのタイトルと本文を作成してください。本文には実装内容と受け入れ条件を含めてください。Issueを作成する前に、3件の内容を提示して確認を待ってください。
```

内容を確認してからIssueを作成します：

1. Copilotが提案した改善案とIssueの本文を確認する
2. 必要に応じて内容を修正する
3. 確認したIssueをGitHubに作成する

作成したIssueは、後半のCloud Agentによる追加機能開発で使うこともできます。

![MCP Issues](github-copilot-workshop/img/mcp-issues.png)

> aside positive
>
> **MCP の利点**: GitHub MCPサーバーを使用することで、Copilotがリポジトリの情報、Issues、Pull Requests、ブランチ情報などのGitHubメタデータに直接アクセスし、より詳細な分析や提案を行うことができます。

## Pull requestの作成とsummaryの生成
Duration: 5

Pushした後の内容について、GitHub.com上でPull Requestを作成しましょう。その際、CopilotにPull Requestの概要を生成してもらいましょう。

1. GitHub上で自分のリポジトリにアクセス
2. **Open a pull request** をクリック
3. Pull Request作成画面で、**Copilotのアイコン** >> **Summary** をクリック

![](https://i.gyazo.com/427b857c2792c058b2fbdca24cd2ad28.png)

Copilotが自動的にPull Requestの概要を生成してくれます。

## Copilot Code Review
Duration: 5

Pull Request上で、Copilotのコードレビュー機能を活用してみましょう。

### Copilotをレビュワーとしてアサイン

**Reviewers** セクションで **Copilot** にレビューを依頼すると、Copilot code review (CCR) が開始されます。Pull Requestのコード変更内容を分析し、潜在的な問題点や改善点を指摘してくれます。CCRはいくつかの思考レベルを設定できますが、ここでは "Lite" を選択してみましょう。

> aside positive
>
> **レビューの自動依頼（オプション）**: リポジトリのルールセットを管理できる場合は、**Settings → Rules → Rulesets** で対象ブランチのルールセットを作成または編集し、独立したルール **Automatically request Copilot code review** を有効にできます。ルールセットが有効になると、対象ブランチへのPull Requestを開いたときにCopilotのレビューが自動で依頼されます。この演習では、上記の手動依頼で進めてください。

![](https://i.gyazo.com/a0c7747b7fcb2e249b43fc02a457e7a2.png)

## Copilot Cloud AgentにPull Requestの修正を依頼
Duration: 5

Copilot Code Reviewは少し時間がかかるので、待っている間にCopilot Cloud Agentに別の修正を依頼しましょう。Pull Requestのコメントで `@copilot` とメンションしながら修正依頼を指示することで、Copilot Cloud AgentがGitHubのクラウド上で動作してコードの修正を行い、Pull Requestに追加コミットしてくれます。

前半ではCopilotにテストコードは作成してもらいましたが、それをGitHub上のGitHub Actionsで動かせるようにはしていなかったため、そのためのワークフローを追加してもらい、CIを回せるようにしてみましょう。次のようにコメントしてみてください。

```
自動テスト用のGitHub Actions用のワークフローを加えてください。
バックエンド・フロントエンド両方テストしてください。 @copilot
```

![](https://i.gyazo.com/88e4b00e47c7e759a124074108bd9956.png)

![](https://i.gyazo.com/039a94e50f80e35629c41c339bc17973.png)

Copilotがコメントに 👀 で反応し、Cloud Agentのセッションが起動してコードの修正を行い、Pull Requestにコミットしてくれます。

![](https://i.gyazo.com/21fe811df8e9abda8d72a8b1fbf33b3a.png)

Workflowの実行をApproveして、CIが通ることを確認しましょう。

## Copilot Code Reviewの結果確認と追加変更
Duration: 5

Copilot Code Reviewの結果を閲覧しましょう。Copilotは以下のようなコメントを残してくれます。

- **Pull Requestのオーバービュー**: コードの変更内容の要約
- **指摘事項**: 潜在的な問題点の指摘
- **改善提案**: コードの品質向上のための具体的な提案

![](https://i.gyazo.com/f0eaa5c3a88556b78d75a9bb134413a9.png)

単純な修正であればコメント上に "Suggested changeset" として提案されるので、"Commit suggestion" をクリックして修正を取り込めます。複雑な変更の場合でも "Fix with Copilot" をクリックすれば、Cloud Agentのセッションが起動して自動的にコードの修正を行い、変更をPull Requestにコミットしてくれます。

## Pull requestのマージと動作確認
Duration: 5

必要な修正を取り込んで、テストがすべてパスしたら、Pull Requestをマージしましょう。

![](https://gyazo.com/5b849a3a8ccf451a93fbab7fe9d1fc2d.png)

PRをマージしたらCodespacesに戻り、`main` ブランチを最新の状態にしてから動作確認します。チャットで以下のように依頼しても良いですし、ターミナルでコマンドを実行しても構いません。

```
PRをマージしたのでmainブランチに戻って動作確認しましょう。
```

ターミナルでは次を実行してください。

```shell
git switch main
git pull --ff-only origin main
```

その後、テストサーバーを起動して、アプリケーションが正しく動作するか確認しましょう。

## Copilot Cloud Agentによる追加機能開発 (オプション)

Cloud Agentを活用して、さらに機能追加を行ってみましょう。

時間に余裕がある場合のオプションです。所要時間の目安は20分です。

Cloud Agentの起動方法はいくつかありますが、ここでは、プロジェクトの改善提案をIssueとして自動生成し、Cloud Agentを活用してみましょう。

(IssueやPull Requestを事前に作らずとも、ブラウザ上のチャットから実装を進めてもらうことも出来ます。)

### GitHub Copilotでのissue自動起票

1. **GitHub.com** にアクセスし、右上の **Copilot** アイコンをクリック
2. Chatのコンテキストに自身のリポジトリが追加されていることを確認
3. 以下のプロンプトを入力します：

```
ポモドーロタイマーのカスタマイズを行うために３つのissueを起票してください。

パターンA: 視覚的フィードバックの強化

円形プログレスバーのアニメーション: 残り時間に応じて滑らかに減少するアニメーション
色の変化: 時間経過に応じて青→黄→赤にグラデーション変化
背景エフェクト: 集中時間中は背景にパーティクルエフェクトや波紋アニメーション

パターンB: カスタマイズ性の向上

時間設定の柔軟化: 25分固定ではなく、15/25/35/45分から選択可能
テーマ切り替え: ダーク/ライト/フォーカスモード（ミニマル）
サウンド設定: 開始音/終了音/tick音のオン/オフ切り替え
休憩時間カスタム: 5/10/15分から選択

パターンC: ゲーミフィケーション要素の追加

経験値システム: 完了したポモドーロに応じてXPとレベルアップ
達成バッジ: 「3日連続」「今週10回完了」などの実績システム
週間/月間統計: より詳細なグラフ表示（完了率、平均集中時間など）
ストリーク表示: 連続日数のカウント表示
```

![GitHub Copilotでのissue作成](github-copilot-workshop/img/github-copilot-issue-creation.png)

### Issueの作成とCloud Agentのアサイン

1. **Copilotが3つのIssue案を作成**します
2. 各Issueの内容を確認し、必要に応じて編集
3. **Create** ボタンをクリックして各Issueを作成
4. Issue画面に遷移後、まず取り組むIssueを1つ選び、**Assignees** セクションで **Copilot** を選択してCloud Agentをアサイン

複数のIssueを同時に進めると、同じファイルへの変更が競合することがあります。まずは1つのIssueのPRを確認してから、次のIssueに取り組みましょう。

![Cloud AgentをIssueにアサイン](github-copilot-workshop/img/coding-agent-assignment.png)

### 期待されるPull Requestの結果

Cloud Agentが選んだIssueにアサインされると、以下のような結果が期待できます：

- **自動的なコード実装**: Issueの要件に基づいた機能実装
- **Pull Requestの作成**: 実装完了後の自動PR作成
- **包括的なテスト**: 単体テストとUIテストの両方を含む

#### パターンA: 視覚的フィードバックの強化

![視覚的フィードバック強化のPR結果](github-copilot-workshop/img/pr-result-visual-feedback.png)

#### パターンB: カスタマイズ性の向上

![カスタマイズ性向上のPR結果](github-copilot-workshop/img/pr-result-customization.png)

#### パターンC: ゲーミフィケーション要素の追加

![ゲーミフィケーション要素のPR結果](github-copilot-workshop/img/pr-result-gamification.png)

> aside positive
>
> **MCP Serverの活用**: GitHub MCP ServerとPlaywright MCP Serverが初期設定としてCloud Agentに含まれています。これにより、単体テストだけではなく、スクリーンショットによるUIの自動チェックも行うことができます。Cloud Agentは実装した機能が期待通りに動作するかを視覚的に検証し、より品質の高いコードを提供します。


## おめでとうございます 🎉
Duration: 5

### 今日学んだこと
このワークショップでは以下のことを学びました：

1. **GitHub Copilot の基本的な使い方**
2. **Agentモードで設計・計画を立て、段階的に実装する方法**
3. **AI をコントロールしながら実装するスペック駆動開発**
4. **Copilot Code ReviewとCloud Agentを活用したPull Requestのワークフロー**

### 次のステップ
- 実際のプロジェクトでCopilotを活用してみる
- より複雑なアプリケーション開発に挑戦する
- Copilotの新機能をキャッチアップする

### リソース

- [GitHub Copilot Documentation](https://docs.github.com/copilot)
- [GitHub Copilot ベストプラクティス](https://docs.github.com/copilot/using-github-copilot/best-practices-for-using-github-copilot)

お疲れさまでした！
