# ChronoAI

**AI-powered historical technology news automation built with n8n and OpenAI.**

ChronoAI collects Hacker News front-page headlines for a calendar day across multiple years, groups selected headlines into themes with an LLM, and delivers a historical technology news digest by email. This is a learning and portfolio project focused on workflow automation.

## Features

- Scheduled daily execution (21:00 in the configured n8n timezone).
- Historical date generation and HTTP requests to Hacker News.
- HTML extraction, data transformation, merging and aggregation.
- AI-powered headline selection, categorization and trend observations using GPT-5 mini.
- Automated Gmail delivery of the generated digest.

## Architecture

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[CreateYearsList]
    B --> C[CleanUpYearList]
    C --> D[SplitOutYearList]
    D --> E[GetFrontPage]
    E --> F[ExtractDetails]
    F --> G[GetHeadlines]
    F --> H[GetDate]
    G --> I[MergeHeadlinesDate]
    H --> I
    I --> J[SingleJson]
    J --> K[Basic LLM Chain]
    L[OpenAI Chat Model] -. Model .-> K
    K --> M[Gmail: Send a message]
```

## Tech stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow orchestration and scheduling |
| JavaScript | Historical date generation |
| HTTP Request / HTML | Fetch and extract Hacker News content |
| OpenAI GPT-5 mini | News selection, categorization and analysis |
| Gmail / OAuth 2.0 | Email delivery |
| JSON | Structured data and portable workflow export |

## Quick start

1. Set up n8n (local or hosted).
2. Import [`workflows/ChronoAI.json`](workflows/ChronoAI.json).
3. Select your own OpenAI and Gmail credentials.
4. Replace `your-email@example.com` with your own recipient email.
5. Check the email type, workflow timezone and schedule.
6. Run a manual test and inspect the received digest before activating the schedule.

See [SETUP.md](SETUP.md) for node-by-node instructions and [SECURITY.md](SECURITY.md) for safe publishing practices.

## Output

The LLM is prompted to select 10–15 headlines, group them by topic, prefix each with its year, and optionally describe notable trends. The original prompt requests Markdown links, but the current extraction configuration does not explicitly collect link targets; verify the digest before relying on links.

## Project status and limitations

- The maintainer reported that the configured workflow runs successfully. This sanitized export was structurally checked but has not been independently executed against live services.
- The original date logic always selects February 19 for the 2007 entry when included. It may also shift dates in some timezones and roll over invalid leap-day dates.
- The HTML extraction depends on the Hacker News page structure. Article URLs are not explicitly extracted as `href` attributes.
- Markdown output may need plain-text delivery or Markdown-to-HTML conversion for consistent email formatting.
- This is a deterministic AI-powered automation using a Basic LLM Chain, not an autonomous tool-calling agent.

## Future improvements

- Correct historical date generation, including timezone and leap-day handling.
- Extract and validate source URLs instead of relying on the LLM to infer them.
- Add retries, error notifications and robust handling of missing historical pages.
- Add HTML email formatting, digest archives and configurable preferences.
- Explore tool-enabled research as a separate extension.

## Credits and attribution

ChronoAI is a customized learning project based on a teacher-provided **Hacker News Throwback Machine** workflow. The maintainer adapted the model integration from Gemini to OpenAI, replaced Telegram delivery with Gmail, configured and tested the workflow, and prepared documentation for reproducibility.

News headlines originate from [Hacker News](https://news.ycombinator.com/). This project is not affiliated with Hacker News or Y Combinator.

**Publication note:** Confirm that the teacher or original rights holder permits redistribution of the workflow before making this repository public. No license for the original workflow was supplied, so this package does not assign a license to third-party material.

## Maintainer

Ubaid Ullah Azam — Artificial Intelligence student
