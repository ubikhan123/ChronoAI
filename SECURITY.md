# Security and safe sharing

The public workflow export removes OpenAI and Gmail credential references, the original recipient email, webhook identifier, instance metadata and top-level workflow/version identifiers. Pinned data is empty and automatic execution is disabled. Local node identifiers are retained for workflow structure.

## Before publishing

- Obtain permission to redistribute the original teacher-provided workflow.
- Never commit API keys, OAuth client secrets, refresh tokens, `.env` files, local n8n databases or real user data.
- Use n8n's credential manager rather than hardcoding tokens in nodes.
- Redact personal email addresses, account identifiers and tokens from screenshots.
- Check staged changes and prior Git history for sensitive information. Removing secrets from the current file does not erase earlier commits.
- Revoke and rotate any credentials that were actually exposed.
- Set your own Gmail recipient before running the imported workflow.
- Treat fetched web content as untrusted; inspect generated reports and links.

No API key or access token was found in the supplied workflow export during the static inspection; credential references are removed as an additional privacy precaution. This is not a full security audit of the n8n instance, Git history or any other repository files.
