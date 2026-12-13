# L05 フック(Hooks)

- コース: 実践Claude Code(Claude Code in action) / セクション: 02 Claudeを設定する
- 出典(日本語版): https://academy.claude.com/ja/courses/claude-code-in-action/hooks
- 出典(英語版): https://academy.claude.com/courses/claude-code-in-action/hooks
- 読んだ日: 2026-12-13
- 前: L04 権限モード / 次: L06 スケジュールタスクとヘッドレス
- 凡例: 【ページ】=レッスン本文の内容 / 【補足】=私(Claude)の整理。公式の記載ではない
- 注意: 本ノートに、勤務先の機密情報、APIキー、トークンは含めない

## 目的

CLAUDE.mdのルールは「依頼」にすぎない。見張っていない長時間の実行で、ルールを確実に守らせたいときは、フックに書く。

## ページの内容

### フックの3部品

- イベント: いつ実行するか(例: ツール呼び出しの直前 = PreToolUse)
- マッチャー: イベントを絞る(例: `Bash|Monitor`)
- コマンド: 実際の処理(スクリプト)
- 3つとも `.claude/settings.json` に書く。`/hooks` で登録を確認する。
- Monitor(バックグラウンド実行)を明示するのは、Bashだけにマッチするフックでは、Monitorのコマンドを書き換えられないため。
- `"if": "Bash(curl *)"` を `command` の隣に足すと、特定のコマンドだけに絞れる。ただし、このフックでは付けない(付けるとMonitorのコマンドが秘密情報つきで実行される)。

### イベントの選択(約30種類。アクションの前に動くフックだけが、そのアクションを止められる)

| したいこと | イベント |
|---|---|
| ツール呼び出しを止める・変更する | PreToolUse |
| 編集後にフォーマット・リント | PostToolUse |
| チェックに通るまでClaudeを動かし続ける | Stop |
| サブエージェントに同じことを | SubagentStop |
| 環境設定・コンテキスト追加 | SessionStart(圧縮後にも発火。新規のみなら `startup` マッチャー) |
| 読み込まれた指示の確認 | InstructionsLoaded |
| 圧縮の前後の処理 | PreCompact / PostCompact |

### 終了コードでブロックする

| 終了コード | 何が起きるか |
|---|---|
| 0 | 成功。出力したJSONがあれば読む |
| 2 | ブロック(ブロック可能なイベントのみ) |
| それ以外(1を含む) | アクションは続行 |

- 終了コード2の意味は、イベントで変わる。
  - PreToolUse: 呼び出しは実行されず、stderrが理由としてClaudeに渡る
  - Stop: Claudeは作業を続け、stderrを読む(残りの作業を伝える)
  - PostToolUse: すでに実行済みなので止まらない。stderrは読む
  - SessionStart / Notification: ブロックされない
- Stop / SubagentStopの抜け穴: stdoutが空で、stderrに `No such file` や `can't open` とあると、Claude Codeは「スクリプトが見つからない」と判断して、Claudeを止めてしまう。失敗したテストの出力に含まれていても同じ。
- 対策: テストを実行するStopフックは、代わりにJSONでブロックする。失敗時に `{"decision": "block", "reason": "..."}` を出力して終了コード0。stdoutに他のものを出さない(余計なテキストや壊れたJSONでも止まれてしまう)。
- reasonにテスト出力を入れるときは、最後の数行を `jq` でエスケープする: `tail -n 50 test.log | jq -Rs '{decision: "block", reason: .}'`

### JSONで許可・拒否・確認する(PreToolUse)

- `permissionDecision`: `allow`(通す)/ `deny`(止める)/ `ask`(判断をユーザーに委ねる)
- `updatedInput` で呼び出しを書き換えられる。入力オブジェクト全体を置き換えるので、変更しないフィールドも含める(省略すると失われる)。
- `ask` なら書き換え後を確認して承認、`allow` なら確認なしで実行。

### ガードレールの例(秘密情報の置換)

- `.claude/hooks/redact-secrets.sh`(要 `jq`、`chmod +x`)。stdinのJSONの `tool_input.command` から `sk_live_...` を探し、`REDACTED` に置換して `ask` を返す。見つからなければ何も出力しない。
- 失敗したフックは、通常ブロックしない(パス間違い、`jq` 未インストールで素通り)。`echo sk_live_test123` で、プロンプトに `REDACTED` と出るかテストする。スクリプトと設定ファイルは一緒にコミットする。
- WSL以外のWindowsでは、このスクリプトは起動せず、マッチャー `Bash|Monitor` がPowerShellを対象外とするため、失敗時ブロックも役に立たない場合がある。

### 圧縮後のコンテキスト復元

- `SessionStart` + `compact` マッチャーで、出力したプレーンテキストがClaudeのコンテキストに入る(例: `git status --short`)。PostCompactの出力は入らない。
- `UserPromptSubmit` / `UserPromptExpansion` も、プレーンテキストをコンテキストに追加できる。

## 日本語版と英語版の違い

違いは見つからなかった(日本語版に「翻訳後に更新」の表示なし。表、コード、注意書きは一致)。動画・画像は比較していない。添付ファイルなし。

## 用語

| 英語 | 日本語 |
|---|---|
| hook | フック |
| event / matcher / command | イベント / マッチャー / コマンド |
| PreToolUse / PostToolUse / Stop / SubagentStop / SessionStart | (イベント名。そのまま使う) |
| exit code | 終了コード |
| standard input / output / error | 標準入力 / 標準出力 / 標準エラー出力 |
| permissionDecision(allow / deny / ask) | 許可の判断(許可 / 拒否 / 確認) |
| updatedInput | 書き換え後の入力 |
| compaction | コンテキスト圧縮 |

## 質疑

### 確認問題

問題: テストを実行するStopフックで、テスト失敗時にClaudeを確実に作業へ戻したい。最も適切な実装は。(A stderr + 終了コード1 / B stderr + 終了コード2 / C `{"decision": "block", "reason": "..."}` を出力して終了コード0 / D CLAUDE.mdに書く)

- 回答: C(理由の記載なし。次回から1行でも書く)
- 評価: 正解。ただし、理由が書かれていないので、理解の深さは確認できなかった。
- 誤答の理由:
  - A: 1は「ブロックしない」。アクションは続行され、Claudeは止まる。
  - B: 一般的なStopなら有効だが、テストを実行するStopでは、失敗出力の文字列でスクリプト不在と誤判定される抜け穴がある。
  - D: 依頼にすぎず、従わないこともある。
- 捨てるもの: Cは、単純さを捨てて、確実さを取る(JSONのエスケープ、stdoutの管理が必要)。

### 追加の質疑(理解の確認)

- `if` の意味: matcherが「どのツールか」の第1段階、`if` が「どんな引数か」の第2段階。`Bash(...)` はBashツール向けの書き方なので、Monitorが条件に合わず、フックが動かなくなると考えられる(理由は本文になく、推論)。
- 終了コードとJSON: 終了コードはJSONの中に書かない。スクリプトが終わるときの戻り値(`exit 2`)。JSONはstdoutに出す別の手段(終了コードは0)。
- 「代わりにJSONでブロックする」の「代わり」: 終了コード2の代わりに、という意味。
- JSONは3種類ある: ①設定のJSON(settings.json)/ ②入力のJSON(stdin。Claude Codeが渡す)/ ③応答のJSON(stdout。スクリプトが返す)。「JSONで許可・拒否・確認する」は③。
- テスト実行の定義場所: settings.jsonには「いつ、どのスクリプトを呼ぶか」、テストの実行と判定は、呼ばれるスクリプトの中に書く。
- Stopのタイミング: Stopは「ターンの終わり」に発火し、実装完了やテスト実行可能な状態を保証しない。質問で終わるターン、計画だけのターンでも走る。スクリプト側で、今テストを走らせる意味があるか(変更の有無、テストの有無など)を判断する設計が必要(私の推論)。
- 応答JSONの形は決まっている(`hookSpecificOutput`、`permissionDecision` などの項目名)。自由なのは、判断のロジック、スクリプトの言語、理由の文章。
- `updatedInput`: 実行前にツール呼び出しの入力を書き換えるフィールド。入力全体を置き換える。
- Claudeは書き換えに気づけるか: 公式リファレンス(https://code.claude.com/docs/en/hooks.md、取得は要約つき)に、Claudeへの通知の記述は確認できなかった。理由(`permissionDecisionReason`)の表示先は、`ask` はユーザーの権限プロンプト、`deny` はClaude、`allow` はデバッグログのみ。権限ルールの評価は、Claudeが送った入力ではなく、フックが返した入力に対して行われる。
- `deny` で代わりのコマンドを自動実行できるか: `deny` そのものにその機能は確認できなかった。方法は、①`deny` + 理由で、Claudeに再実行させる、②`updatedInput` で差し替えて実行、③スクリプト自身が別処理を実行(副作用に注意)。

## 課題

- 自分の言葉で、「終了コード」「stdoutのJSON」「settings.jsonのJSON」の違いを説明する。
- Stopフックでテストを走らせるとき、「今テストを走らせる意味があるか」をどう判断するか、1つ案を書く。

## 【補足】

- ガイドv1.0との関係
  - Task 1.4: 決定論的な強制(フック、前提条件ゲート)と、プロンプトによる誘導の区別。
  - Task 1.5: Agent SDKのフック(PostToolUseでデータ形式の正規化、ツール呼び出しの傍受で返金額の上限などを強制)。ガイドの例はAgent SDKのフックで、今回のClaude Codeの `settings.json` のフックとは、実装場所が違う。考え方(確実さが必要ならフック)は共通。細部まで同じかは確かでない。
  - 終了コード2や `permissionDecision` などの細部がガイドに載っているかは、検索した範囲で見当たらなかった。
- 前の学習とのつながり: 101 L12の復習。新しい点は、`updatedInput`、Stopの抜け穴とJSONブロック、SessionStartの `compact` マッチャー。L04の「auto + stopフック」の、Stopフックの具体像でもある。
- 捨てるもの: フックは、確実さを得る代わりに、スクリプトの保守と、失敗時に素通りするリスクを負う。CLAUDE.mdは手軽だが、確実さを捨てている。
- 未確認: 約30種類のイベントの全容(フックリファレンスに一覧)。Stopフックの無限ループ防止の仕組み。`if` の正確な書式と、Monitorへの効き方。Bash以外のツールの入力フィールド。
