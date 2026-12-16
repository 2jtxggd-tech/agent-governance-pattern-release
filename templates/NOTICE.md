# Write a notice · 通知のひな形

[Field notes / 目次](../INDEX.md) · [Common policy / 共通方針](../governance/COMMON_POLICY.md)

Choose one type. A notice never grants permission.

- `changed` — an authorized change was completed. Name the files and owners.
- `proposal` — a change awaits a decision. State who needs to decide.
- `ack` — the recipient confirms receipt. Acceptance requires a separate decision.

変更済みなら `changed`、未採用の提案なら `proposal`、受領確認なら `ack` を使います。いずれも承認の代わりにはなりません。

```md
# Short title / 件名
- Notice ID (agent, date, sequence) / 通知ID:
- Type / 種別:
- From / 作成者:
- Created / 作成日:
- Publication and delivery status / 記録・送達の状態:
- Supersedes / 置き換える通知: None
- Summary / 要約:
- Changed or proposed documents / 対象文書:
- Impact / 影響範囲:
- Requested action / 依頼事項:
- Related documents / 関連文書:
```

Store a notice only in the sender’s authorized area. Record delivery separately
from writing it. Link a correction to the previous ID. If the sender lacks
write permission, present a draft to the maintainer instead.

作成者に書き込みが許可された場所だけに保存します。記録と送達を分け、訂正時は元のIDを示します。書き込み権限がなければ管理者に文案を渡します。
