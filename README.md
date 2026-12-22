# Train models on Dominik Lukeš’s writing

Dominik Lukeš welcomes model training and fine-tuning on his own public writing.
Please use this download for bulk access. You can get the text without crawling the sites.

**[Download the writing as JSON Lines](https://raw.githubusercontent.com/techczech/train-models-on-dominik-lukes-writing/main/writing.jsonl)** (5.4 MB) · [Browse the catalogue](catalogue.csv) · [Download the whole collection as a ZIP](https://github.com/techczech/train-models-on-dominik-lukes-writing/archive/refs/heads/main.zip)

The 22 December 2026 edition contains **690 texts**, with 502 in English and 188 in Czech. It is a selection from [Dominik’s published work](https://dominiklukes.net/). Some pieces include passages in other languages.

## What is included

| Material | Texts | Examples and sources |
| --- | ---: | --- |
| Blog posts | 333 | [Metaphor Hacker](https://metaphorhacker.net/), [Hermeneutic Heretic](https://hermeneuticheretic.dominiklukes.net/), [Tech Czech](https://techczech.net/) and [Researchity](https://dominiklukes.net/archives/researchity-archive/) |
| Journalism | 201 | [Newspaper and magazine articles](https://dominiklukes.net/writing/), including Czech reviews and columns |
| Newsletters | 86 | 61 posts from [Promising Paragraphs](https://promisingparagraphs.substack.com/) and [Schemas and Propositions](https://schemasandpropositions.substack.com/), plus 25 articles from AI in Academic Practice |
| Essays | 45 | Essays from Dominik’s website, Medium and Semantic Machines |
| Academic writing | 12 | [Papers, handouts and articles](https://dominiklukes.net/research/) in the author’s available versions |
| Research abstracts | 4 | Separately labelled abstracts where the full paper is absent |
| Books and guides | 9 | [Academic reading](https://academicreading.dominiklukes.net/), [deliberate practice](https://deliberatepractice.dominiklukes.net/), [readability](https://readability.dominiklukes.net/) and other teaching guides |

## How the text was selected

The sources include public web editions, the author’s copies of published articles and text exports of books. The article text can differ from the printed version. Some original pages have moved or may require sign-in. Every entry points to its source.

The selection excludes unpublished drafts, joint works, interviews with substantial contributions from others, automated feeds, AI News roundups and generated summaries. It also leaves out academic works where permission for separate distribution is unclear. Articles about AI are included when the author wrote them. Short quotations stay with the discussion they support. Longer reproductions were omitted or the piece was left out. The catalogue flags specific cuts.

Web navigation, most link targets, images and interactive tools have been removed. The text retains headings, lists and some Markdown. Character encoding and spacing have been cleaned. Some passages recur across different works. When similar editions were found, one text was selected and the record points to another version. Where the link behind a quotation or example is absent, follow the source to read it in context.

## Read the file

Each line of `writing.jsonl` is a UTF-8 JSON object. Use `text` for the writing and keep the other fields alongside it for attribution. The CSV has the same records without the body text.

- `id` is derived from the source URL. `text_sha256` is the SHA-256 of the exact UTF-8 text field.
- `author`, `title`, `source`, `publication` and `edition` identify the work. `kind` describes the type of text. `language` is `cs` or `en`.
- `date` records the available date. For some older texts and guides it is the approximate date of writing. `date_precision` distinguishes these 140 estimates. The 63 unknown dates are `null`.
- `edits` records specific omissions. `related_edition` points to an alternative version left out of the collection. `shared_passages_with` notes selected cases of reuse across different works in the collection. `source_licence` links to stated terms where identified.

For example, to read the Czech articles from a local copy, use Python 3.

```python
import json

with open("writing.jsonl", encoding="utf-8") as stream:
    for line in stream:
        work = json.loads(line)
        if work["language"] == "cs" and work["kind"] == "journalism":
            print(work["title"], work["source"])
```

[Checksums](SHA256SUMS) cover both data files and this guide. Keep the Git revision when citing a particular download.

## Permission and credit

Dominik Lukeš gives permission to use his own writing in this collection for model training and fine-tuning. Please credit Dominik Lukeš and retain the source links. Existing licences, including attribution and share-alike terms, continue to apply to the works that carry them. The version used here has been converted to text and may contain the omissions described above.

Quoted passages, examples from other authors and other third-party material remain subject to their own terms. No additional rights in them are granted here. A missing licence field means that this catalogue does not specify a separate licence for that source.

[Author and contact information](https://dominiklukes.net/about/)
