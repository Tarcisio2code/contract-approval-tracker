# Build the desktop flow

Create `Contract Approval Tracker` in **Sequence mode** with **Power Fx** disabled. Add the actions to the `Main` subflow.

## 1. Capture the contract title

Add **Display input dialog** with the title `Contract Approval Tracker`, the message `Enter the sample contract name:`, and **Input type** set to `Single line`. Rename `UserInput` to `ContractTitle` and keep `ButtonPressed` for this dialog.

## 2. Capture and map the decision

Add **Display message** with the title `Contract review`. Enter `Do you want to approve this contract?` on the first line and `%ContractTitle%` on the next line. Select the **Yes - No - Cancel** button set. Rename its `ButtonPressed` output to `DecisionButton`.

| Branch | Condition | Action |
| --- | --- | --- |
| If | `%DecisionButton%` equals `Yes` | **Set variable** `DecisionStatus` to `Approved` |
| Else if | `%DecisionButton%` equals `No` | **Set variable** `DecisionStatus` to `Rejected` |
| Else | Remaining result | **Stop flow** with **End flow** set to **Successfully** |

## 3. Capture reviewer details

Add both **Display input dialog** actions after the decision block's `End`. Use `Single line` for the input type in both dialogs.

| Dialog title | Message | Input variable | Button variable |
| --- | --- | --- | --- |
| Reviewer | `Enter the reviewer's name:` | `ReviewerName` | `ReviewerButton` |
| Decision comment | `Decision: %DecisionStatus%` followed by `Enter a short comment:` on the next line | `DecisionComment` | `CommentButton` |

## 4. Write the history record

1. Add **Get current date and time** using the system time zone. Keep its output as `CurrentDateTime`.
2. Add **Convert datetime to text**. Use `%CurrentDateTime%` and the custom format `yyyy-MM-dd HH:mm:ss`. Name the output `DecisionTimestamp`.
3. Add **Write text to file**. Choose an absolute file path ending in `approval_log.txt` inside an existing writable folder. Enable **Append new line** and set **If file exists** to `Append content`.

Use the following text in the write action.

```text
%DecisionTimestamp% | %ContractTitle% | %DecisionStatus% | %ReviewerName% | %DecisionComment%
```
