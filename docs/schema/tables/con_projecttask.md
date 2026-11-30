# Project task (`con_projecttask`)

A piece of work on a Contoso project.

- Ownership: user or team
- Type: standard

## Columns

| Column | Display name | Type | Required | Description | Details |
| --- | --- | --- | --- | --- | --- |
| `con_name` | Name | text (primary name) | required |  | max 200 |
| `con_duedate` | Due date | date | none | When the task should be finished. | behaviour dateOnly |
| `con_estimatedhours` | Estimated hours | decimal | none | How long the task should take. | min -100000000000, max 100000000000, precision 2 |
| `con_notes` | Notes | text | none | Anything the team should know about the task. | max 2000 |
