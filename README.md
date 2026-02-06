# Typesense Skill

An AI [agent skill](https://agentskills.io/home) that allows you to interact with [Typesense](https://typesense.org) in intuitive, high-level way. This skill equips your agent with core capabilities to work with Typesense — schema introspection, search queries, document operations, and LLM-ready context generation.

## Setup

Clone this repo. Or install in one command with [skills.sh](https://skills.sh/):

```bash
npx skills add https://github.com/manifoldhiker/typesense-skill
```

1. Set environment variables:

```bash
export TYPESENSE_HOST=https://your-instance.typesense.net
export TYPESENSE_API_KEY=your_api_key
```

2. Install dependencies:

```bash
cd scripts && npm install
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (read by the agent) |
| `api-reference.md` | Search params, filter syntax, field types, best practices |
| `examples.md` | Workflow examples and JS client usage |
| `scripts/` | Runnable helper scripts |

## Quick start

```bash
# Generate LLM-ready schema context
node scripts/generate_schema_context.js --collections products

# Search
node scripts/search.js products "wireless headphones"

# Create collection from JSON schema
node scripts/create_collection.js schema.json

# Bulk import
./scripts/import_documents.sh products data.jsonl
```

`generate_schema_context.js` is translated from the `generate_schema_prompt()` function in Typesense's `natural_language_search_model_manager.cpp`.
