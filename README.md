# Nodevista for Claude, ChatGPT and Gemini

Work in your [Nodevista](https://nodevista.com) portal from your AI assistant: companies, contacts, deals, support tickets, tasks, roadmap, documents and reports.

You need a Nodevista account and to be an admin of your organisation. You sign in on Nodevista's own page and choose **Read only** or **Read and write**. The assistant then has your permissions, in that one organisation, until you revoke it in Settings → Integrations → AI assistants (MCP).

## Install

- **Claude:** Customize → Connectors → find Nodevista, or add `https://nodevista.com/api/v1/assistant` as a custom connector.
- **Claude Code:** `/plugin marketplace add heykris-git/nodevista-plugin`, then `/plugin install nodevista@nodevista`.
- **ChatGPT:** Plugins → find Nodevista → Connect.
- **Gemini CLI:** `gemini extensions install https://github.com/heykris-git/nodevista-plugin`.
- **Antigravity:** `agy plugin install https://github.com/heykris-git/nodevista-plugin`.

Every other way, and help: [nodevista.com/ai-assistants](https://nodevista.com/ai-assistants)

## Try

- Which of my open deals have gone quiet?
- Brief me on a company before my next meeting.
- Which support tickets have waited longest for a reply?
- Make a report of new companies per month this year.

## Data

Nodevista sends the assistant only what a request needs. See the [privacy policy](https://nodevista.com/privacy). Questions: support@nodevista.com
