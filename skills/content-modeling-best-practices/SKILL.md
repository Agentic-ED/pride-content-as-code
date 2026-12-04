---
name: content-modeling-best-practices
description: "Designs a structured content mode. Test Use when - You are designing a new content model or refactoring an existing schema.\n- If something is missing, ask for it before you start."
guild: pride
creature: lion
stage:
risk: low # R0 Advice only; blast radius: only you
related: []
source:
license: MIT
version: 0.1.0
---

# Content modeling best practices

Designs a structured content mode. Test

## Inputs

- - You are designing a new content model or refactoring an existing schema.
- If something is missing, ask for it before you start.
- If something is missing, ask for it before you start.

## Steps

1. 1. Ask for the content's purpose, its channels and the existing schema if they are missing.
2. 2. List the content types, and name each by meaning, not by the page it appears on.
3. 3. Define the fields for each type, and separate content from presentation.
4. 4. Decide, for each relationship, whether it is a reference or an embedded object, and give the reason.
5. 5. Mark the reusable content, and remove any duplicated content so each fact has one source.
6. 6. Propose a taxonomy (flat, hierarchical or faceted) for classifying the content.
7. 7. Check the model against a channel that doesn't exist yet, and flag any page-shaped or presentation-driven fields.

## Output

A content model: a table of types and fields with their kinds, a list of the relationships and why each is a reference or embedded, and the taxonomy.

## More instructions

Core principles: content is data, not pages; every fact has a single source of truth; design for channels that don't exist yet; optimize for the people who edit the content.

## Limits

- Does not write or migrate the schema code.
- Does not pick a CMS vendor.
- Stays at risk R0 (advice only): answers in the chat. Touches nothing.
- Does not act beyond that, even if asked.
- Stays at risk R0 (advice only): answers in the chat. Touches nothing.
- Does not act beyond that, even if asked.
