# Read a purchase-order PDF into a structured record

[Noca Workers (Prompt to Worker)](https://noca.ai/prompt-to-worker/) are digital workers built from a description. This demo is that prompt and the [live agent](https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea912c1a474730b542c6c0110de6e581fcad4c9fb7c3a) Noca built from it. The same job is what an [AI Digital Employee](https://noca.ai/digital-employee/) does with a document.

## What the demo does

Give the agent `demo/sample-data/purchase-order.pdf`. It should extract the vendor, PO number, date, line items, and total, show that record, and let the visitor download it as JSON.

The PDF is fictional: Harbor Analytics GmbH, PO-2026-0142, two line items, total 26800. Open the live agent at https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea912c1a474730b542c6c0110de6e581fcad4c9fb7c3a.

## Flow

```mermaid
flowchart LR
  pdf[Purchase-order PDF] --> agent[Noca worker]
  agent --> record[Vendor, lines, total]
  record --> file[Download JSON]
```

## Quick start

1. Open the live demo: https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea912c1a474730b542c6c0110de6e581fcad4c9fb7c3a
2. Run it on `demo/sample-data/purchase-order.pdf` and download the JSON record.
3. To rebuild it, paste the prompt below into Noca and attach that PDF.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=ai-agent-builder-demo).

## The exact prompt

```text
Create a public agent that reads the attached purchase-order PDF. Extract the vendor, PO number, date, line items, and total into a structured record. Show the record and add a Download button for the JSON. No login and no ERP.
```

## How it works

The sample PDF is the input. Noca reads it and returns the fields. This repository does not parse the PDF itself. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live agent linked in this repo. It is the Noca worker built from the prompt. This repository does not parse the PDF itself.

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
