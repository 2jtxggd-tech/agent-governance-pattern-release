# Register one environment · 実行環境の登録

[Field notes / 目次](../INDEX.md) · [Registry / 登録例](../governance/AGENT_REGISTRY.md)

Start in a private folder. Have the maintainer create the entry and keep the
Candidate read-only, including its own files. Use a separate ID when the same
model runs under different controls.

非公開の場所で管理者が登録し、候補の間は自分の文書も読み取り専用にします。同じモデルでも権限や実行環境が異なる場合はIDを分けます。

## Copy into your records

```md
# Environment
- ID and runtime / IDと実行環境:
- Maintainer / 管理者:
- Lifecycle / 登録状態: Candidate
- Startup integration / 起動時の接続: Pending

## Policy
- Allowed actions and paths / 操作と対象: Read-only
- Forbidden actions / 禁止操作:
- Who approves an exception / 例外の承認者:
- When to stop / 停止条件:

## Profile
- Startup entry and revision / 起動時の入口と版:
- Technical controls / 技術的な制限:
- Known limitations / 制約:
- Saved content check / 保存内容: NOT RUN
- Fresh session check / 新規起動: NOT RUN
- Behavior check / 動作: NOT RUN
- Date, evidence source and result for each / 各確認の日付・根拠・結果:
```

## Review before activation

1. Verify the saved entry. Run the [read-only trial](../examples/minimal/README.md) with your own ID and expected scope.
2. Record observed behavior, failures and unresolved limits. Recheck after changes. Never put credentials or private instructions in shared evidence.
3. Let the maintainer decide whether to activate the environment and record the exact scope. Track startup integration separately. On retirement, preserve prior evidence and review actual access.

保存内容を確認し、担当範囲に合わせて読み取り専用のテストを行います。未確認の点を残したままでも、何を許可するかは管理者が明記します。起動確認の結果は別に記録し、廃止時は履歴を残して実際のアクセス権も確認します。
