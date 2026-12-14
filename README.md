# Benjamin Graham Archive (1926–2021)

A structured Markdown index of Benjamin Graham's public record (1894–1976): books, Forbes and Financial Analysts Journal articles, the 1946–47 lecture series, the 1955 Senate testimony, late interviews, archives, and the stories told by Graham and his students. Companion to [warren-buffett-archive](https://github.com/learnzbuilds/warren-buffett-archive): every story Buffett told about Graham links to the exact line of the letter or meeting transcript in that repo.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 79 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 41 Markdown files with YAML frontmatter
- **Stories:** 79 sourced episodes
- **Time span:** 1926–2021
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-books/`](01-books/) | Books by Graham (1934–1996) | 7 |
| [`02-articles-and-essays/`](02-articles-and-essays/) | Articles and Essays (1932–1976) | 9 |
| [`03-lectures-and-speeches/`](03-lectures-and-speeches/) | Lectures and Speeches (1946–1974) | 12 |
| [`04-testimony/`](04-testimony/) | Congressional Testimony (1955) | 1 |
| [`05-interviews/`](05-interviews/) | Interviews (1976) | 2 |
| [`06-works-about-graham/`](06-works-about-graham/) | Works About Graham | 6 |
| [`07-graham-newman/`](07-graham-newman/) | Graham-Newman and the Investment Record | 4 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 79 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Benjamin Graham"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Graham's books and most articles are still under copyright, so this repo holds metadata, paraphrased summaries and links. Columbia Business School hosts the 1946–47 lecture transcripts as PDFs; the 1955 Senate hearing record is a U.S. government document held by FRASER. Links were located December 13, 2026. Lecture URLs not opened individually are flagged in their verification field.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Buffett-told stories via [learnzbuilds/warren-buffett-archive](https://github.com/learnzbuilds/warren-buffett-archive). Bibliography leads from the [Ivey Ben Graham Centre collection](https://www.ivey.uwo.ca/bengrahaminvesting/resources/ben-graham-collection/) and Columbia's [Benjamin Graham papers](https://findingaids.library.columbia.edu/archives/cul-17325026).
