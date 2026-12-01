# Setup guide

## 1. Prerequisites

- A running n8n instance with the OpenAI Chat Model, Gmail and Basic LLM Chain nodes available.
- An OpenAI API account with access to `gpt-5-mini` (or another compatible model).
- A Gmail account connected through n8n's Google OAuth credentials.
- Internet access from n8n to Hacker News, OpenAI and Gmail.

## 2. Import

Open the n8n workflow editor, use the workflow menu's **Import from File** option, and select `workflows/ChronoAI.json`. The export is inactive and intentionally contains no credential selections.

## 3. Configure the OpenAI Chat Model

Open **OpenAI Chat Model** and select or create your own OpenAI credential. Select `gpt-5-mini`, or a model available to your API account. API usage can incur charges.

## 4. Configure Gmail

Open **Send a message**:

| Field | Value |
| --- | --- |
| Credential | Your own Gmail OAuth credential |
| Resource | Message |
| Operation | Send |
| To | Replace `your-email@example.com` with your email |
| Subject | ChronoAI — Daily Tech News Lookback |
| Email type | Text (recommended for the current Markdown prompt) |
| Message | Expression: `{{ $json.text }}` |

If the LLM output field differs, use the actual output field displayed in n8n. For an HTML newsletter, add an explicit Markdown-to-HTML conversion or change the prompt and validate the resulting HTML.

## 5. Node-by-node overview

| Node | Responsibility |
| --- | --- |
| Schedule Trigger | Starts daily at 21:00 |
| CreateYearsList | Generates historical dates back toward 2007 |
| CleanUpYearList | Retains the dates array |
| SplitOutYearList | Produces one item per date |
| GetFrontPage | Requests the Hacker News archive for each date; batches one request with a 3-second interval |
| ExtractDetails | Extracts headline text and page date using CSS selectors |
| GetHeadlines | Keeps the headlines array |
| GetDate | Keeps the extracted date |
| MergeHeadlinesDate | Combines the two branches by position |
| SingleJson | Aggregates items into a single data array |
| Basic LLM Chain | Creates the digest from the aggregated input |
| OpenAI Chat Model | Supplies the language model |
| Send a message | Sends the generated digest to Gmail |

## 6. Test before activation

Run manually in the editor. Inspect the dates, HTTP responses, extracted headlines, merged data, and final LLM output. Verify the actual email in your inbox. Check for unsupported or invented source links and date anomalies. During debugging, you can temporarily limit the historical range in the Code node to reduce requests and model usage.

Check the workflow timezone in settings (or the instance timezone if inherited). The schedule is set to 21:00; change it if desired. Only activate/publish the schedule after confirming the recipient and successful test.

## 7. Troubleshooting

| Symptom | Check |
| --- | --- |
| Credentials missing after import | Select your own OpenAI and Gmail credentials |
| OpenAI 401 / 429 | API key, account limits, available model and billing |
| Gmail authorization error | Reconnect Google OAuth; check granted scopes |
| Empty headlines | HTTP response body and HTML selectors |
| Missing or incorrect URLs | Explicitly extract link `href` attributes; do not rely on model-generated URLs |
| Wrong dates | Original date generator has known edge cases; check its output |
| No daily execution | Schedule, timezone, activation and whether n8n is running |

The core node logic was preserved from the supplied working export. Known limitations are documented rather than silently changing the tested workflow.
