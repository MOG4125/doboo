# doboo CLI

'doboo' is a command-line tool to search for people by name across GitHub, Wikipedia, and Wikidata and print a deduplicated list of results with links.

Usage:

Make the script executable and run it directly:

    chmod +x doboo
    ./doboo "Ada Lovelace"

Or run with Python:

    python doboo "Ada Lovelace"

You can limit sources with flags: --no-github, --no-wikipedia, --no-wikidata. Set GITHUB_TOKEN in the environment to increase GitHub rate limits.
