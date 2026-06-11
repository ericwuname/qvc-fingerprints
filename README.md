# QVC Fingerprints — Community Gene Pool

> The shared fingerprint database for QVC (QA of Vebe Coding).
> **145 verified fingerprints** across 6 languages.

## Structure

```
verified/           # Human-reviewed fingerprints
├── python/         # 23 Python fingerprints
├── javascript/     # 20 JavaScript fingerprints
├── universal/      # 26 Universal (cross-language)
├── react/          # 0 React fingerprints
└── go/             # 15 Go fingerprints
candidates/         # Auto-generated, pending review
stats.json          # Fingerprint statistics
```

## Fingerprint Schema

```json
{
  "fingerprint_id": "CWE-089",
  "category": "sql_injection",
  "pattern_name": "SQL Injection via String Interpolation",
  "description": "SQL query built with f-string from user input",
  "abstract_signature": "cursor.execute(f'SELECT * FROM {user_input}')",
  "severity": "critical",
  "confidence": 0.93,
  "fix_template": "Use parameterized queries...",
  "ai_blindspot": "boundary_condition",
  "verified_projects": [],
  "cwes": ["CWE-89"],
  "language": "python"
}
```

## Contributing

```bash
qvc scan .                    # Scan your project
qvc contribute                # Generate contribution PR
```

Or manually:
1. Fork this repo
2. Add fingerprints to `candidates/`
3. Open a PR with validation evidence

## License

MIT — Same as QVC
