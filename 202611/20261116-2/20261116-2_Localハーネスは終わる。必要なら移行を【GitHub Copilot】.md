---
html:
  embed_local_images: true
  embed_svg: true
  offline: true
  toc: true
export_on_save:
  html: true
---

# Localハーネスは終わる。必要なら移行を

:::warning
業務でのAI利用は各所属のルールに従ってください。
:::

:::caution
GitHub Copilot Chat（VS Code）の利用者向けに書いています。
:::

:::info
本記事ではGitHub Copilot Chatを扱い、Copilot CLIは適用対象外となります。
:::

## はじめに

### この記事で扱うこと

VS Code 1.146（2026年11月11日リリース）で、GitHub Copilot Chatの「Local」ハーネスが非推奨となり、2027年2月の削除が告知されました。  
新しいチャットでは、すでに「Copilot」ハーネスが既定です。  
ただし、Localで使い続けてきた設定の中には、Copilotハーネスで読み込まれないものや、書き換えが必要なものがあります。  

本記事で整理するのは、次の3点です。  

- Localハーネスがなくなると、何が変わるのか
- 移行するときに、設定の種類ごとに何を確かめるか
- 移行したあと、動くことをどう確かめるか

読み終えると、自分の設定のうち何を移す必要があり、移したあと何を確認すればよいかが分かります。  
Localで特別な設定をしていなければ、移す作業はほとんどありません。  

:::caution
本記事は2026年11月15日時点の公式ドキュメントをもとに作成しています。
:::

### 何が変わるのか

ハーネスは、エージェントの作業（ツールの呼び出し、コンテキストの管理、コードの変更）を取りまとめる仕組みです。  
使うモデルとは別物で、どちらのハーネスでもGitHub Copilotを使うことに変わりはありません。  

| | Local | Copilot |
| --- | --- | --- |
| 実装 | VS Code独自の従来の実装 | Copilot SDK（Copilot CLIなどと共通） |
| 動く場所 | エディタのウィンドウ内。閉じると作業が止まる | Agent Host。ウィンドウを閉じても続けられる |
| 状況 | 1.146で非推奨、2027年2月に削除 | 1.143から新しいチャットの既定 |

削除までの間、Localは機能が凍結され、新しい機能や改善はCopilotハーネスに向けられます。  

:::info
「Session Target」には、環境によって「Claude」や「Codex」も並びます。これらは各社のSDKで動く別のハーネスであり、本記事の対象外です。
CopilotのセッションでモデルにClaudeを選んでも、Claudeハーネスに切り替わるわけではありません。
普段の作業はCopilotハーネスで行い、モデルの選択欄から使いたいものを選びます。
:::

:::source
VS Code Release Notes「Visual Studio Code 1.146 — Copilot harness and deprecation of the Local harness」
<https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness>

VS Code Release Notes「Visual Studio Code 1.143 — Copilot harness as the default」
<https://code.visualstudio.com/updates/v1_143#_copilot-harness-as-the-default>

VS Code Docs「Choose an agent harness」
<https://code.visualstudio.com/docs/agents/run/agent-harnesses>
:::

## 移行の前に

### 今のハーネスを確かめる

エディタのチャットでは、タイトルの先頭にそのセッションのハーネスが表示されます。  
新しいチャットでは、入力欄の「Session Target」で選ぶ仕組みです。  

既存のセッションのハーネスは、あとからモデルを変えても、別の画面で開き直しても変わりません。  
Localで始めた会話は、明示的にCopilotへ引き継がない限りLocalのままです。  

### 移行が必要なものを洗い出す

Copilotハーネスで読み込まれないものや、書き換えが必要なものは、VS Codeが一覧にしてくれます。  

1. 新しいチャットを開き、「Session Target」で「Copilot」を選ぶ。  
![alt text](img/01.png)
2. コマンドパレットから「Chat: Open Customizations」を実行する。  
![alt text](img/02.png)
3. 「Migrations」を選ぶ。  
![alt text](img/03.png)

ここに何も出てこなければ、移行の作業はほぼ不要です。  
項目が並んでいる場合は、移行の前にワークスペースの設定ファイルをコミットするか、バックアップを取っておきます。  
ユーザープロファイルの設定も移す場合は、そちらのバックアップも必要です。  
移行元と移行後のファイルが同期されないため、元に戻したくなったときはこの控えが手がかりになります。  

:::caution
移行機能は実験的機能（Experimental）です。
本記事では、VS Codeが変換を行う「Migrate」だけを扱います。
:::

:::source
VS Code Docs「Move from the Local to the Copilot harness」
<https://code.visualstudio.com/docs/agents/run/move-to-copilot>

VS Code Docs「Migrate customizations to the Copilot harness」
<https://code.visualstudio.com/docs/agent-customization/migrate-customizations>
:::

## 種類ごとの注意点

### MCPサーバー

移行すると、MCPサーバーの設定ファイルの場所が変わります。  

| 移行前 | 移行後 |
| --- | --- |
| ワークスペースの`.vscode/mcp.json` | ワークスペース直下の`.mcp.json` |
| ユーザープロファイルの`mcp.json` | `~/.copilot/mcp-config.json` |

「Migrate」で移したあとに確かめるのは次の点です。  

- `${workspaceFolder}`などの変数は、移行時の値（自分のPCの絶対パス）に置き換わって書き込まれる。`.mcp.json`をコミットすると、そのパスが共有され、ほかの人の環境では動かない
- `${config:...}`も、設定の値がそのまま書き込まれる
- 移したサーバーには`tools: ["*"]`（すべてのツールを使える）が付く。使うツールだけに絞り直す
- 移行に成功した設定は、移行元から削除される

パスワード入力（`password`型）を使っているサーバーは、自動では移行されません。  
Copilotハーネスではこうした入力を使うサーバーが読み込まれないため、そのままではツールが使えなくなります。  
環境変数を参照する形（`${環境変数名}`）に書き換え、値は環境変数として渡してください。  
値そのものを設定ファイルに書き込むことは避けましょう。  

### プロンプトファイル

Copilotハーネスは、プロンプトファイル（`*.prompt.md`）を読み込みません。  
「Migrate」を使うと、プロンプトファイルはSkillに変換されます。  

- 変換後のSkillには`disable-model-invocation: true`が付き、これまでどおり`/`から自分で呼び出したときだけ使われる
- プロンプトファイルで指定していた`agent`・`model`・`tools`は引き継がれない。省かれた項目は、移行後にVS Codeが一覧で示す

特定のモデルやツールを前提にしていた場合は、変換後のSkillを一度動かして結果を確かめてください。  
モデルを固定したいときは、カスタムエージェントの`model`で指定する方法があります。  

### フック

フックには自動の移行がありません。  
設定ファイルとスクリプトの両方を、自分で書き直します。  
CopilotハーネスのフックはCopilot CLIと同じ仕組みで動き、Localとの主な違いは次のとおりです。  

| | Local | Copilot |
| --- | --- | --- |
| 設定ファイルの`version` | なし | `version: 1`が必要 |
| タイムアウトの指定 | `timeout` | `timeoutSec` |
| 拒否の返し方 | `hookSpecificOutput`の中に`permissionDecision` | トップレベルに`permissionDecision` |
| 判定しないとき | 何も出力しない | 何も出力しないか`{}`を返す（`allow`は返さない） |

Copilot本来の形式では、イベント名は`preToolUse`のような先頭小文字で、入力の項目も`toolName`・`toolArgs`になります。  
`PreToolUse`のように先頭大文字で書くとVS Code互換の形式になり、入力は`tool_name`・`tool_input`のままです。  

失敗したときの扱いも、Localと同じではありません。  
Copilotハーネスの`preToolUse`は、スクリプトがエラーや0以外の終了コードで終わると、ツールの呼び出しを拒否します。  
スクリプトが見つからない場合や途中で落ちた場合も、止まる側に倒れる仕組みです。  
一方、タイムアウトしたときは拒否されず、通常の権限確認に進みます。  

もう1つ、Localでフックを無効にしていた設定（`chat.useHooks`など）は、Copilotハーネスに引き継がれません。  
Copilotハーネスは複数の場所のフックを合わせて実行するため、これまで無視されていたフックが動き出すことがあります。  
移行元と移行後のフックを、両方有効なまま残さないようにしてください。  

:::source
VS Code Docs「Migrate customizations to the Copilot harness」
<https://code.visualstudio.com/docs/agent-customization/migrate-customizations>

GitHub Docs「GitHub Copilot hooks reference」
<https://docs.github.com/en/copilot/reference/hooks-reference>
:::

### ユーザープロファイルの指示とカスタムエージェント

保存先に「ユーザー」を選んで作った指示ファイルやカスタムエージェントは、Copilotハーネスでは読み込まれません。  
VS Codeのユーザーデータに保存され、どのリポジトリでも効く設定です。  
リポジトリの`.github/`に置いたもの（`copilot-instructions.md`、`instructions`、`agents`）は、そのまま使えます。  
ユーザー保存のものを「Migrations」の「Your profile」から移すと、`~/.copilot/instructions`と`~/.copilot/agents`にコピーされ、内容は変わりません。  

移したファイルは、Settings Syncの対象外です。  
複数のPCでVS Codeを使っている場合は、PCごとに確かめます。  

### Copilotハーネスで使えなくなるもの

ツールセット（ツールをまとめて名前を付けたもの）と、チャット参加者（`@名前`で呼ぶもの）は、Copilotハーネスでは使えません。  
ツールを絞りたい場合は、カスタムエージェントの`tools`に書きます。  
`@vscode`のような組み込みの参加者は、エージェントに直接質問する形に置き換えてください。  

### 以前の記事の設定を使っている場合

以前の記事「お願いではなく、仕組みで止める」では、「ローカル」と「Copilot」の両方のフック設定を紹介しました。  
Localがなくなると、「ローカル」用の設定はそのままでは使えません。  
「Copilot」用の設定（`version: 1`・`timeoutSec`・`matcher`を書き、スクリプトに`-Copilot`を付けるもの）は、Copilotハーネスの形式です。  
両方を同じリポジトリに置いている場合は、「ローカル」用を外します。  

Skillやカスタムエージェントの記事で紹介した場所（`.github/skills`、`~/.copilot/skills`、`.github/agents`）は、Copilotハーネスでも標準の置き場所です。  

## やってみよう

:::note
今すぐ実施しなくとも、時間のあるときに確かめてみるといいでしょう。
:::

### 小さな作業で、移行後に動くことを確かめる

「移した」ことと「動く」ことは別です。  
Localで使っていた設定がある場合は、次の順で確かめます。  

1. Localで問題なく動いている小さな作業を1つ選び、期待する結果と、使うツールや設定をメモする。
2. ワークスペースの設定ファイルをコミットするか、バックアップを取る。ユーザープロファイルの設定も移す場合は、そちらのバックアップも取る。
3. 新しいチャットを開き、「Session Target」で「Copilot」を選ぶ。
4. 自動移行できる項目は、「Chat: Open Customizations」→「Migrations」で選び、「Migrate」を押す。フックなど手作業が必要なものは、前章の注意点に沿って書き直す。
5. 移行後のファイルを開き、前章の注意点（絶対パス、`tools: ["*"]`、省かれた項目）を確かめる。
6. Copilotの新しいセッションで、指示を言い直さずに手順1の作業を依頼する。
7. 期待どおりの結果になったか、移行元と移行後の設定が両方有効になっていないかを確かめる。

問題がなければ変更をコミットし、使わなくなった古いファイルを片付けてください。  

### 続けたい会話を、Copilotへ引き継ぐ

Localで進めていた会話は、Copilotハーネスで続けることも可能です。  

1. Localのセッションをエディタで開く。
2. その入力欄の「Session Target」で「Copilot」を選ぶ。

会話の履歴とコンテキストが引き継がれます。  
引き継ぎは一方通行で、Localには戻せません。  
ハーネスによって使えるモデル・ツール・権限が異なることがあるため、続ける前に確かめておきます。  

:::source
VS Code Docs「Move from the Local to the Copilot harness」
<https://code.visualstudio.com/docs/agents/run/move-to-copilot>
:::
