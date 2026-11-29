# Read a purchase-order PDF into a structured record

[Noca Workers (Prompt to Worker)](https://noca.ai/prompt-to-worker/) are digital workers built from a description. This demo is an agent that reads a purchase-order PDF and returns a structured record. The same job is what an [AI Digital Employee](https://noca.ai/digital-employee/) does with a document.

## What the demo does

Give the agent `demo/sample-data/purchase-order.pdf`. It should extract the vendor, PO number, date, line items, and total, show that record, and let the visitor download it as JSON.

The PDF is fictional: Harbor Analytics GmbH, PO-2026-0142, two line items, total 26800. There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  pdf[Purchase-order PDF] --> agent[Noca worker]
  agent --> record[Vendor, lines, total]
  record --> file[Download JSON]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and attach `demo/sample-data/purchase-order.pdf`.
3. Publish the agent, run it on that PDF, and download the JSON record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=ai-agent-builder-demo).

## The exact prompt

```text
Create a public agent that reads the attached purchase-order PDF. Extract the vendor, PO number, date, line items, and total into a structured record. Show the record and add a Download button for the JSON. No login and no ERP.
```

## How it works

The sample PDF is the input. Noca reads it and returns the fields. This repository does not parse the PDF itself. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the agent is published in Noca. Until then, the prompt in demo/prompt.md and the sample PDF are the demo.

### What file does the agent read?

demo/sample-data/purchase-order.pdf. It is a fictional PO for Harbor Analytics GmbH, number PO-2026-0142, with two line items and a total of 26800.

### What should the structured record contain?

Vendor, PO number, date, each line item with quantity and amount, and the total. The visitor should be able to download that record as JSON.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, using the Builder tools. Give the assistant the sample PDF. Do not paste a workspace URL into this repo.

### Why is there no extraction script in this repo?

A local PDF parser would not show a Noca worker. The published agent is the demo. The PDF is only the input file.

### How is this different from the document generation demo?

Document generation fills a template and writes a PDF. This demo reads a PDF and returns a structured record.

## Related Noca products

- [Noca Workers (Prompt to Worker)](https://noca.ai/prompt-to-worker/)
- [AI Digital Employee](https://noca.ai/digital-employee/)
- [Document Generation](https://noca.ai/document-generation/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- Customer story: [vHive](https://noca.ai/customers/vhive/)
- Comparison: [Noca vs Power Automate](https://noca.ai/compare/noca-vs-power-automate/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
