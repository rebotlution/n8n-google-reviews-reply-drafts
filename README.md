# n8n Google reviews reply drafts

n8n workflow that answers new Google reviews. A language model classifies each review and drafts a reply in the reviewer's language. Safe cases are published. The rest go to your team as a draft in Slack. Every review is logged to Google Sheets.

## What it does

1. Polls Google Business Profile for new reviews.
2. Classifies the review: sentiment, topics, `needs_human`.
3. Drafts a reply in the language of the review, using the tone you set.
4. Publishes the reply if the review has 4 or 5 stars and `needs_human` is false.
5. Otherwise it does not publish. It sends the draft to a Slack channel for review.
6. Appends the review, the classification, the reply and the status to a Google Sheet.

## Flow

```
New Google Review
  -> Settings and Review Fields
  -> Classify and Draft Reply   (OpenRouter Chat Model + Classification Output Format)
  -> Build Review Record
  -> Can Auto-Publish?
       true  -> Publish Reply       -> Log to Google Sheets
       false -> Send Draft to Team  -> Log to Google Sheets
```

## Requirements

- n8n with the Google Business Profile, Slack and Google Sheets nodes (all built in).
- Google Business Profile API access for your Google project. Google must approve it before the API works.
- Credentials in n8n:
  - Google Business Profile OAuth2
  - OpenRouter API key (any OpenAI-compatible chat model node also works)
  - Slack (bot token with `chat:write`, bot invited to the channel)
  - Google Sheets OAuth2

## Node versions

Built against these node versions:

| Node | Type | typeVersion |
|---|---|---|
| New Google Review | `n8n-nodes-base.googleBusinessProfileTrigger` | 1 |
| Settings and Review Fields | `n8n-nodes-base.set` | 3.4 |
| Classify and Draft Reply | `@n8n/n8n-nodes-langchain.chainLlm` | 1.9 |
| OpenRouter Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenRouter` | 1 |
| Classification Output Format | `@n8n/n8n-nodes-langchain.outputParserStructured` | 1.3 |
| Build Review Record | `n8n-nodes-base.set` | 3.4 |
| Can Auto-Publish? | `n8n-nodes-base.if` | 2.4 |
| Publish Reply | `n8n-nodes-base.googleBusinessProfile` | 1 |
| Send Draft to Team | `n8n-nodes-base.slack` | 2.7 |
| Log to Google Sheets | `n8n-nodes-base.googleSheets` | 4.7 |

The workflow also has three sticky notes.

## Setup

1. Import `workflow.json` into n8n (Workflows, Import from file).
2. Create the credentials listed above and assign them to the nodes that use them.
3. Create a Google Sheet with a tab named `Reviews` and the header row below.
4. In `New Google Review`, pick the account and location. Set the same account and location in `Publish Reply`.
5. In `Log to Google Sheets`, set the document (replace `YOUR_SHEET_ID`) and the sheet name.
6. In `Send Draft to Team`, set the Slack channel (replace `YOUR_SLACK_CHANNEL_ID`).
7. In `Settings and Review Fields`, set `business_name`, `tone` and `auto_publish_min_stars`.
8. In `OpenRouter Chat Model`, set the model you want to use.
9. Run the workflow once with a past review pinned as test data. Check the draft before you activate it.

## Sheet columns

Header row, in this order:

| Column | Content |
|---|---|
| `logged_at` | Time the row was written |
| `review_date` | Time the review was created |
| `review_id` | Full review resource name |
| `reviewer` | Reviewer display name |
| `stars` | 1 to 5 |
| `comment` | Review text |
| `language` | Language code detected by the model |
| `sentiment` | positive, neutral, negative or mixed |
| `topics` | Comma-separated tags |
| `needs_human` | true or false |
| `needs_human_reason` | Short reason when `needs_human` is true |
| `reply` | Drafted reply |
| `status` | `published` or `sent_for_review` |

## Adapt the prompt

The rules are in the system message of `Classify and Draft Reply`. The business name and tone come from `Settings and Review Fields`.

- Tone: edit the `tone` field. Example: "Formal. Use the plural 'we'. No exclamation marks."
- Length and format: edit the "Task 2" list in the system message.
- What counts as `needs_human`: edit the `needs_human` line in "Task 1". Add the cases your team always wants to see, for example mentions of a specific product line.
- Output fields: if you add a field to the output, add it to the example in `Classification Output Format` and map it in `Build Review Record`.

## Adapt the auto-publish rule

The rule is the `auto_publish` field in `Build Review Record`:

```
stars >= auto_publish_min_stars AND needs_human is false AND reply is not empty
```

- Change the star threshold in `Settings and Review Fields`.
- To never publish automatically, set `auto_publish` to `false`. Every reply then goes to Slack.
- To also require a positive sentiment, add `&& $json.output.sentiment === 'positive'` to the expression. Update the `status` field the same way.

If you prefer email to Slack, replace `Send Draft to Team` with a Send Email or Gmail node. Keep its output connected to `Log to Google Sheets`.

## Known limitations

- The trigger polls. Replies are not instant. The default interval is 15 minutes.
- The workflow replies once per review. It does not edit or delete existing replies.
- Reviews without text are classified from the star rating alone. The drafted reply is generic.
- The `status` column records the decision. If `Publish Reply` fails, the row is not written, so check the failed execution.
- The reviews feed reports ratings as words (ONE to FIVE). The workflow converts them to numbers.
- The drafts are not translated for the team. Slack shows the draft in the review's language.
- Account and location are set in two nodes. Change both when you switch locations.
- Google Business Profile API quotas apply.
- One location per workflow. Duplicate the workflow for more locations.
- The review and reply resource names are passed as plain text values. If your n8n version expects the list mode in `Publish Reply`, select the review mode that matches the trigger output.

## About

Built and maintained by [Rebotlution](https://rebotlution.com), an AI agency in Barcelona that builds custom AI agents and process automation.

Contact: info@rebotlution.com

## License

MIT. See `LICENSE`.
