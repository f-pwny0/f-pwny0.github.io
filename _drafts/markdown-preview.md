---
title: Markdown preview
date: 2026-12-08 12:00:00 +0900
categories: [Preview, Markdown]
tags: [markdown]
mermaid: true
---

This draft checks the standard Chirpy layout and Markdown rendering before a real post is written.

## Table

| Feature | Preview |
|:---|:---|
| Code | Syntax highlighting and line numbers |
| Diagram | Mermaid |
| Notes | Footnotes |

## Code

```c
if (length > sizeof(buffer)) {
    return -1;
}
```

## Diagram

```mermaid
flowchart LR
    A[Input] --> B[Check] --> C[Result]
```

## Footnote

The citation marker renders as a footnote.[^preview]

[^preview]: Local preview content only.
