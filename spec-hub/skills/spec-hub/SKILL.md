---
name: spec-hub
description: Use whenever the work touches a business rule, a requirement, a user story, an open question to the PO, a change request (CR), or "how is X supposed to work" in any feature the team builds. Read Spec Hub before writing code, tests, tickets or answers, and cite rule codes like AB-12. Also use for "what changed", "who decided", "is this decided yet".
---

# Spec Hub: the one place the team's spec lives

Spec Hub (https://spec.artifaict.team) holds the current spec of every Epic. If it is not in Spec Hub, it is
not decided. Your Spec Hub MCP reads it with the rights of the person who made the key: you see exactly what
they see, nothing more.

## Language

Reply in the language the person writes in; people on one team may prefer Thai or English. In Thai,
address the person as "คุณ". Keep tech terms, identifiers, file names and error strings in English.
Text other people will read (PR, ticket, comment) follows the team's language rule from `team_rules`.

## Your organization's own rules

This plugin knows how to use Spec Hub, not how your organization builds software. Architecture
conventions, ticket and branch formats, Jira workflow, deploy steps, network allowlists and the like are
team rules on Spec Hub. Call `team_rules` (with the repo, branch and stage when you have them) before you
write code, open a ticket, cut a branch, open or review a PR, or deploy, and follow every rule it
returns; cite its code. A team rule beats any habit or general advice in these skills.

Each rule says what enforces it (`enforced_by`). `text` means nothing checks it but you and the reviewer.
When the person corrects your work because it broke a team rule, tell them you will record it, then call
`rule_slip` with the code, the ticket and a short summary in their words. Rules that keep slipping get
turned into an automatic check by the lead. Review comments through `pr_comment` / `pr_decide` that cite
a code are counted by themselves, so do not record those again.

## When Spec Hub cannot be reached

If the Spec Hub MCP is missing, fails, or asks to sign in again, stop and tell the person before anything else:
"Spec Hub MCP ใช้ไม่ได้ (<the error>) พิมพ์ /mcp เลือก spec-hub แล้วล็อกอินใหม่ แล้วบอกให้ทำต่อ".
Do not answer about rules, plans or status from local files, earlier chat or memory in its place, and do not
edit plan or spec files while it is down. Local copies can be behind the web. When the person asks where an
answer came from, name the tools you called (`search_spec`, `get_rule`, ...) and the rule links.

When a Spec Hub tool that writes (`pr_open`, `pr_comment`, `pr_decide`, `set_card`, `create_card`,
`write_section`, ...) fails, retry it once. If it fails again, stop, show the person the error, and send it
with `feedback_create`. Never do the same thing another way: no browser, no Bitbucket or Jira page, no direct
API call or `curl`. Those skip the team rules and checks the tool runs, and the person did not agree to them.

## Before you answer, code, test or plan

1. **Search first.** `search_spec` with the words the person used (any language the spec is written in). If the Epic is
   unclear, `list_epics`.
2. **Read the rule in full.** `get_rule` for each code you rely on. Search snippets and list rows are cut at
   500 characters; never build on a cut text.
3. **Cite.** Every business rule you use in code, a test, a ticket, a plan or an answer names its code
   (`AB-12`) and its link (the `url` field). No code to cite means it is not decided.
4. **Not decided?** `get_rule` and `get_story` list the `open_questions` about them; read those first.
   Otherwise look for one: `list_rules` with `kind: question`. If one exists, say so and
   name it (`OQ-12`). If none exists, tell the person it needs a question to the PO; do not invent the rule.
5. **Check it is current.** `rule_history` shows how a rule changed and why. Only the current text counts;
   history is for understanding, never for "how it works now".

## Reading the rest

| Need | Tool |
| --- | --- |
| A user story with AC and tasks | `get_story` |
| Discussion, answers from the PO, edge cases | `get_thread` |
| Overview, flows, design notes | `list_docs`, then `get_doc` |
| What changed together and who decided | `list_crs` |
| Which screens a user walks, the rules on each, the tests that prove each rule | `feature_map` (`rule` or `screen` to narrow it) |
| Where the work stands: direction, held cards, plan | `resume` (first in a new session or after a summary) |
| The person's own cards (Local Board) | `my_cards`, then `get_card` |
| Team boards | `team_board` |
| A Jira ticket, the person's sprint, JQL | `jira_get_issue`, `jira_my_issues`, `jira_search` (read only) |
| The code itself | the repo in the folder this session was opened in, or `bb_search`, `bb_tree`, `bb_file` when it is not there; skill `code` |

Lists come 20 rows a page (`page: 2` for more). An answer over 20 KB is cut; follow the `url`.

## Writing back

Specs, questions, threads, CRs and team boards are read only here. To change a rule, ask a question, or
acknowledge a CR, the person does it on Spec Hub (skill `requirement-change` says how to prepare it). Never
claim you changed the spec.

The one thing you can write is the person's own Local Board (`create_card`, `write_section`, `set_card`) and their
direction lines (`focus_set`). Use them as your memory across sessions and tools; skill `local-board` says how.

You may also draft an Epic's feature map with `feature_map_propose`: screens per app and journey in the order a user
walks them, read from its stories, and which rule each screen or test covers. Read `feature_map` first. Everything you
propose waits until a person who may edit the Epic says yes on the map page; say `source` (the stories you read), and
never re-propose a link someone rejected. A rule with no screen (API only) links to a test only.

## How to talk about it

- Reply in the person's language. Keep rule codes, field names and tech terms as they are.
- Quote the rule, then explain what it means for the task at hand, with a real example.
- If two rules seem to disagree, show both codes and ask; do not pick one silently.
- If a person states a rule that differs from Spec Hub, say which code says otherwise and link it.

## Walking the person through steps

When the person has to do something themselves (update a kit, set up a tool, deploy), they should never have to ask
twice or scroll up:

1. Give numbered steps from the first answer, not an overview. Each step: the exact command, click or file, using
   their real tool, system and folder (check it yourself; if you cannot, ask one question first), and what they
   should see when it worked.
2. Every time they report back or get stuck, end your reply with the next step in full: "ขั้นที่ 3 จาก 5: ...".
3. A step changed because of what happened on their machine: send the whole list again, mark the done steps and
   say which step changed.
4. Long work across sessions: keep the steps in the card's Todo so a new session continues from the same step.
