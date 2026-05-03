Check all files in Sources/Papers and Notes/Papers using the rules below.

## Naming rules for Sources/Papers
Format: `YYYY_affiliation_title.pdf`

- All lowercase, no spaces
- Exactly three fields separated by underscores
- Hyphens for multi-word titles e.g. `discovery-bench`
- Year must be a valid 4-digit year
- Affiliations should be abbreviated without hyphens e.g. `openai`, `sakana`
- Spell-check each hyphen-separated word in the title as an English word — flag misspellings, ignore proper nouns and abbreviations
- No double underscores, trailing underscores, or double hyphens
- Ignore system files e.g. `.DS_Store`

## Orphan check for Notes/Papers
1. Strip extensions from all .md files in Notes/Papers and all .pdf files in Sources/Papers
2. Flag every .md whose base name has no matching .pdf

## Output format
Run all checks silently, then print:
1. A numbered list of all violations, each with filename and rule broken
2. A pass/fail summary with counts