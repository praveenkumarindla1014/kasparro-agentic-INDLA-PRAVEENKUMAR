
## OVERVIEW 

This project transforms a single product JSON into three complete content pages using a fully modular, rule‑based agentic system.

## Generated pages:

product_page.json
faq.json (20 deterministic, auto-generated Q&A)
comparison_page.json

This system uses no external data and relies only on the product fields given in the assignment.

# ParserAgent → Normalizes product data
# BlockExtractorAgent → Creates reusable blocks
# QuestionGeneratorAgent → Auto-generates 20 Q&A
# ComparatorAgent → Compares product A & B
# TemplateEngine → Renders JSON pages
# ValidatorAgent → Validates with JSON schema
# WriterAgent → Saves output + manifest
# Agents Explained

## ParserAgent
Cleans product JSON
Generates product ID
Extracts numeric prices
Normalizes list fields


## BlockExtractorAgent
Creates reusable content blocks:
title-block
benefits-block
usage-block
safety-block
price-block



## QuestionGeneratorAgent

Fully rule-based Q&A generation

Uses only given product fields

Produces exactly 20 non-duplicate questions



## ComparatorAgent

Compares:
concentration
ingredients
benefits
price




## TemplateEngine
Reads template JSON
Applies source, depends_on, rules
Builds final product page structure




## ValidatorAgent
Uses jsonschema
Ensures output JSON correctness

## WriterAgent
Writes JSON files in /outputs
Generates manifest.json (SHA256 hashes)

# Kasparro AI Agentic Content Generation System — Praveen

## How to Run

pip install -r requirements.txt
python -m src.orchestrator --input data/input_product.json --product_b data/product_b.json --out outputs/

## Output Files
- outputs/product_page.json  
- outputs/faq.json  
- outputs/comparison_page.json  
- outputs/manifest.json  


