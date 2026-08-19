# doboo: people search CLI

This repository now contains a lightweight CLI tool named `doboo` to search for people by name across GitHub, Wikipedia, and Wikidata.

Files:
- doboo - the CLI script (make executable)
- search_people.py - original script (kept for compatibility)
- requirements.txt - dependencies
- README.md - basic usage

Install dependencies and run:

    pip install -r requirements.txt
    chmod +x doboo
    ./doboo "Ada Lovelace"

You can set environment variable GITHUB_TOKEN to use a GitHub token for higher rate limits.
