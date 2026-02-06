---
name: typesense
description: Search, index, and manage documents in Typesense collections. Use when the user mentions Typesense, asks about search indexing, needs help with search queries, collection schemas, or document import/export for Typesense.
---

# Typesense Skill

Schema management, document operations, search queries, and LLM-ready context generation for Typesense.

## Prerequisites

Set these environment variables (via `.env` or shell):

```bash
TYPESENSE_HOST=https://your-instance.typesense.net
TYPESENSE_API_KEY=your_admin_or_search_api_key
TYPESENSE_PORT=443        # optional, defaults to 443
TYPESENSE_PROTOCOL=https  # optional, defaults to https
```

Install the Typesense JavaScript client:

```bash
cd scripts && npm install
```

## Primary Workflow: Natural Language → Typesense Query

This is the core use case — converting user questions into structured Typesense queries.

**Step 1**: Generate schema context for the target collections:

```bash
node scripts/generate_schema_context.js --collections products --sample-values
```

**Step 2**: Use the generated context in a prompt:

```
Given this Typesense schema:
[paste generated context]

Convert this natural language query to Typesense search parameters:
"Show me laptops under $1000 from Apple or Dell, sorted by rating"
```

**Step 3**: Execute the generated query:

```bash
node scripts/search.js products "laptop" \
  --filter "price:<1000 && brand:=[Apple,Dell]" \
  --sort "rating:desc"
```

## Core Operations

### Schema Introspection

Generate LLM-ready schema descriptions:

```bash
# All collections
node scripts/generate_schema_context.js

# Specific collections with sample values
node scripts/generate_schema_context.js \
  --collections products,articles \
  --sample-values \
  --max-facet-values 10

# Save to file
node scripts/generate_schema_context.js --output schema_context.txt
```

### Document Search

```bash
# Simple search
node scripts/search.js products "wireless headphones"

# With filters and sorting
curl "${TYPESENSE_HOST}/collections/products/documents/search?\
q=laptop&query_by=name,description&\
filter_by=price:[500..2000]&&category:=Electronics&\
sort_by=rating:desc&facet_by=brand,color&per_page=20" \
  -H "X-TYPESENSE-API-KEY: ${TYPESENSE_API_KEY}"
```

### Collection Management

```bash
# Create collection from schema file
node scripts/create_collection.js schema.json

# List collections
curl "${TYPESENSE_HOST}/collections" \
  -H "X-TYPESENSE-API-KEY: ${TYPESENSE_API_KEY}"

# Delete collection
curl -X DELETE "${TYPESENSE_HOST}/collections/{collection}" \
  -H "X-TYPESENSE-API-KEY: ${TYPESENSE_API_KEY}"
```

### Document Operations

```bash
# Bulk import (recommended for large datasets)
./scripts/import_documents.sh products products.jsonl

# Single document
curl -X POST "${TYPESENSE_HOST}/collections/products/documents" \
  -H "X-TYPESENSE-API-KEY: ${TYPESENSE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"id":"prod-001","name":"Wireless Headphones","price":99.99}'

# Delete by query
curl -X DELETE "${TYPESENSE_HOST}/collections/products/documents?\
filter_by=status:=archived" \
  -H "X-TYPESENSE-API-KEY: ${TYPESENSE_API_KEY}"
```

## Helper Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `generate_schema_context.js` | LLM-friendly schema descriptions | `node scripts/generate_schema_context.js --collections products` |
| `search.js` | Search wrapper with filter/sort args | `node scripts/search.js <collection> <query>` |
| `create_collection.js` | Create collection from JSON schema | `node scripts/create_collection.js schema.json` |
| `import_documents.sh` | Bulk JSONL import via upsert | `./scripts/import_documents.sh <collection> <file.jsonl>` |

## Debug Checklist

- Verify `TYPESENSE_HOST` includes protocol (`https://`)
- Confirm `TYPESENSE_API_KEY` has required permissions
- Check filter syntax (common errors: wrong operators, missing colons)
- Validate field names match schema exactly (case-sensitive)
- Ensure numeric fields use correct type (`float` vs `int32` vs `int64`)
- For import errors, validate JSONL format (one object per line, no trailing commas)

## Additional Resources

- For search parameters, filter syntax, field types, and best practices, see [api-reference.md](api-reference.md)
- For workflow examples (autocomplete, faceted search, semantic search, multi-tenant), see [examples.md](examples.md)
- Official docs: https://typesense.org/docs/
