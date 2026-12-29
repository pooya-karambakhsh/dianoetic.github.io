---
layout: insight
title: "BiblioQ: First Version"
description: "An early Python tool for querying Web of Science exports in plain English, with every query's SQL shown and logged."
permalink: /insights/biblioq
thumbnail: /assets/img/biblioq.jpg
date: 2026-12-12
---

<div style="text-align: center;">
  <img src="/assets/img/biblioq.jpg" alt="BiblioQ First Version" style="max-width: 700px; width: 100%;">
</div>

I've published the first version of BiblioQ, a Python tool for working with Web of Science exports. It imports WoS plain-text files into a deduplicated SQLite database, then lets you ask questions in plain English. The app shows the SQL it generates and the results, and logs every query.

BiblioQ is the new name for the BiblioPy work I wrote about in my earlier posts on [author counting in Bibliometrix](/insights/bibliometrix-author-counting-validation) and [Web of Science date fields](/insights/web-of-science-date-fields). I renamed it because the BiblioPy name was already taken by an unrelated project.

It is a first step towards a Python library with LLM capabilities, not a finished product. Author matching has known gaps, OpenAlex ingestion isn't built yet, and it runs from a clone rather than PyPI. The LLM sees your question, the database's structure and common values from a few categories, such as document types, languages and countries. Titles, abstracts and author names from the database are not sent, and the app only runs read-only queries.

Code and docs are on [GitHub](https://github.com/pooya-karambakhsh/biblioq) under the MIT licence. Feedback and issues are welcome.
