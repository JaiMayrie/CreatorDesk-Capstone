# CreatorDesk saved outcome evidence

The records below were observed on December 4, 2026. Times are visible `updatedAt` values in EST (UTC−5), not measurements of task duration. The images have been cropped and flattened with the account identifier redacted; the visible result fields are unchanged.

| Image | Record | Visible stored result | Updated at |
| --- | --- | --- | --- |
| `01_Approval_Post_01.png` | `posts/seed_cd_20261204_review_25` — Demo Review Post 01 | `Approved`; review comment empty | 6:40:38 PM |
| `02_Changes_Requested_Post_02.png` | `posts/seed_cd_20261204_review_24` — Demo Review Post 02 | `Changes Requested`; comment begins “Please revise the opening sen…” | 7:48:17 PM |
| `03_Revision_Resubmission_Post_02.png` | Same Post 02 record | `In Review`; caption begins “Revised opening sentence for the Creat…”; earlier feedback retained | 7:51:24 PM |

The title and document references distinguish the tested Post 01 from the separate pre-seeded “Demo Approved Post.” Post 02 is not shown subsequently becoming Approved. The screenshot field text is truncated; these notes quote only visible prefixes.

`04_Dynamic_Filter_Controls.png` and `05_Dynamic_Filter_Error.png` come from the same error screenshot. The controls show Instagram and Changes Requested. The notification reports a Firestore security-rules error on `reviewPostListView`: missing or insufficient permissions. The working fallback uses fixed Instagram/In Review query values. The visible dropdowns do not control that fixed query, and the dynamic-filter root cause remains unconfirmed.

## Interpretation

The three record images support saved approval, reviewer feedback, and a revision/resubmission outcome. They do not establish a continuous or timed app run, usability results, live pagination, or every deployed security restriction. The separate archived emulator summary reports local automated tests; its environment and scope remain distinct.

For the required final presentation, follow `../presentation/SHOWCASE_RUN_OF_SHOW.md` and demonstrate the real application live or with an actual screen recording. No video is included in this package.
