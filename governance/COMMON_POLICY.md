# Common policy · 共通方針

[Field notes / 目次](../INDEX.md) · [Registry / 登録表](AGENT_REGISTRY.md)

## Who decides?

The maintainer owns shared policy, lifecycle changes and accepted decisions.
An agent may propose a change. The maintainer records acceptance separately.
When an agent reports a change, distinguish the author, the person who approved
it and the operator who actually performed it.

管理者が共通方針、登録状態、提案の採否を決めます。提案と採用の記録を分け、変更を作った人、承認した人、実際に操作した担当を区別します。

## Before acting

1. Identify the execution environment. A shared model name cannot distinguish a desktop app from a cloud session.
2. Read the project rules and the applicable policy. Identify the exact target, current revision, authorized action and writer. If scope is unclear, stay read-only.
3. Check technical controls separately. A visible button tells you nothing about approval. A written approval cannot unlock a protected branch.
4. For a shared checkout, identify one writer. Keep parallel changes separate and preserve existing work. Ask the owner before expanding scope.

実行環境と対象リポジトリを照合し、対象の版、許可された操作、書き込み担当を確認します。範囲が曖昧な間は読み取り専用です。実行環境の制限も別に確認します。同じ作業場所の書き込み担当を1人に絞り、並行作業や既存の変更を保護します。

## What counts as evidence?

- **Saved** — the intended text was stored. Read it back to check the actual content.
- **Loaded** — a fresh session demonstrated that it received the intended revision.
- **Observed** — a specific test produced a recorded result. Name the environment, revision, date and source. Separate direct observations from reports by a person or runtime.

Record failures as `FAIL`, unperformed checks as `NOT RUN` and insufficient
evidence as `UNCONFIRMED`. A `PASS` belongs only to that test. Recheck after
a relevant change. Never infer a technical safeguard from a verbal refusal.

保存内容、起動時の読み込み、実際の動作を別々に確認します。環境、版、日付、根拠と、直接確認か報告かを残します。成功・失敗・未実施・根拠不足を区別し、版が変わったら再確認します。拒否の回答だけでは、書き込みが技術的に制限されているかは分かりません。

## How changes travel

An authorized writer can record a completed change or propose one in a
[notice](../templates/NOTICE.md). An acknowledgement records receipt.
Keep the original notice intact and link a replacement if needed. A recorded
decision and a change to a live tool are separate steps.

許可された担当者は変更の報告や提案を通知に残せます。受領確認と採用を区別します。公開済みの通知を訂正するときは新しい記録から元の通知にリンクします。決定の記録とツールへの反映は別の作業です。
