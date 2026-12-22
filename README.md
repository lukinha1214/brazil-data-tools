# Banquinhas Tools API — deploy

Single-file, stdlib-only Python service with **42 tools** for AI agents
and programs. No dependencies, no database, no stored data.

## Run
```
python3 app.py            # PORT env, default 8000
```
- `GET /health` · `GET /` index · `GET /tools`
- `GET /openapi.json` · `GET /catalog.json` (example payload per tool)
- `POST /tools/<slug>` with JSON body
- `POST /mcp` — MCP streamable HTTP (JSON-RPC: initialize, ping, tools/list, tools/call) exposing 6 paid-pain tools: lead-list-cleaner, transcript-cleaner-rag, html-to-markdown-rag, nfe-xml-parser, pix-key-batch-validator, anonimizador-documento-br

## Tools
- `POST /tools/brazil-id-check` — Brazil ID Check
- `POST /tools/ptbr-money-date-parser` — PT-BR Money & Date Parser
- `POST /tools/csv-cleaner` — CSV Cleaner & Schema Profiler
- `POST /tools/json-repair-flatten` — JSON Repair & Flatten
- `POST /tools/url-utm-cleaner` — URL & UTM Cleaner
- `POST /tools/email-list-cleaner` — Email List Cleaner
- `POST /tools/brazil-address-parser` — Brazil Address Parser
- `POST /tools/brazil-business-days` — Brazil Business Days & Holidays
- `POST /tools/pii-redactor` — PII Redactor for Agents
- `POST /tools/receipt-text-parser` — Receipt Text Parser
- `POST /tools/jwt-decoder` — JWT Decoder & Expiry Check
- `POST /tools/cron-explainer` — Cron Expression Explainer
- `POST /tools/markdown-table` — CSV to Markdown Table Converter
- `POST /tools/color-contrast` — WCAG Color Contrast Checker
- `POST /tools/text-diff` — Text Diff & Similarity
- `POST /tools/slug-generator` — Slug & Username Generator
- `POST /tools/unit-converter` — Unit Converter API
- `POST /tools/iban-validator` — IBAN Validator & Parser
- `POST /tools/lead-list-cleaner` — Lead List Cleaner & Deduplicator
- `POST /tools/html-to-markdown-rag` — HTML to Markdown & RAG Chunker
- `POST /tools/seo-meta-audit` — SEO Meta Audit from HTML
- `POST /tools/transcript-cleaner-rag` — Transcript Cleaner & RAG Chunker
- `POST /tools/phone-validator` — Phone Validator & E.164 Formatter Bulk
- `POST /tools/product-feed-cleaner` — Product Feed Cleaner & Deduplicator
- `POST /tools/chatclean` — ChatClean API
- `POST /tools/brazildoc-check` — BrazilDoc Check
- `POST /tools/nfe-xml-parser` — NF-e XML Parser & Totals Checker
- `POST /tools/bank-statement-br` — Brazil Bank Statement CSV Normalizer
- `POST /tools/pix-expense-classifier` — Pix Expense Classifier PT-BR
- `POST /tools/contract-fields-ptbr` — Contract Fields Extractor PT-BR
- `POST /tools/company-dedup-cnpj` — Company Dedup by CNPJ Root & Branch
- `POST /tools/cep-address-batch` — CEP Address Batch Checker BR
- `POST /tools/pix-key-batch-validator` — Pix Key Batch Validator
- `POST /tools/boleto-barcode-converter` — Boleto Barcode Converter Batch
- `POST /tools/whatsapp-link-batch` — WhatsApp Link Batch Generator BR
- `POST /tools/marketplace-fee-split` — Marketplace Fee & Net Split Calculator

## Deploy (Render free)
New Web Service from this folder/repo, plan **Free**,
start `python3 app.py`, health check `/health`. Stop if a card is asked.
After deploy, replace `REPLACE-WITH-RENDER-URL` in `openapi.json`
with the live URL and verify `/health` plus one POST per tool.

Honest score: new service, no users or sales claimed.
