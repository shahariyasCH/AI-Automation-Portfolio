# AI Automation Portfolio

A collection of sanitized n8n workflow demonstrations showcasing marketing analysis, appointment booking, and social messaging automation.

## Projects

- **Meta Ads Analysis Demo** — validates audit inputs and prepares an illustrative audit result.
- **WhatsApp Appointment + Supabase Demo** — demonstrates appointment validation and booking flow.
- **Instagram & Facebook AI Bot Demo** — demonstrates message intake, deterministic intent classification, and reply drafting.
- **Combined AI Automation Portfolio** — routes requests to the relevant demo branch.

## Import into n8n
1. Download a workflow JSON file.
2. In n8n, choose **Import from File**.
3. Review nodes and configure your own credentials/endpoints before activating.
4. Use [test_payloads.json](./test_payloads.json) for sample requests.

## Demo limitations
These are portfolio demonstrations, not production-connected systems:
- Meta Ads does not call live Firecrawl, Apify, Gemini, Google Slides, or WhatsApp APIs.
- Appointment booking uses n8n static workflow data for demo storage. Supabase is not connected; static storage is not concurrency-safe.
- The social bot uses deterministic rules. No LLM, Meta Graph API, voice transcription, or persistent chat memory is connected.
- The combined workflow demonstrates routing among the demo branches.

## Production hardening
Before production use, configure credentials in n8n Credentials, verify webhook signatures, use database-backed idempotency, enforce unique booking slots with database transactions, add retries/backoff and dead-letter handling, implement human handoff, apply URL allowlists and SSRF protections, add rate limits, and define PII consent and retention policies.

## Security
Never commit API keys, access tokens, passwords, customer data, or client-specific workflows. Use sanitized test data and environment-specific credentials.

## Author
**Shahariyas C.**  
GitHub: [@shahariyasCH](https://github.com/shahariyasCH)  
LinkedIn: [Profile](https://www.linkedin.com/in/shahariyas-c-35ba31309)
