# AGENTS.md

This repository contains the source files for the book
_Embedded Computing Systems_.

Automated agents and contributors must preserve the editorial intent,
planned structure, writing style, and Antora organization described in this
repository.

## Required reading

Before writing, revising, reorganizing, or reviewing book content, read:

1. `README.adoc`
2. `OUTLINE.adoc`
3. `STYLE_GUIDE.adoc`

These files are authoritative for different aspects of the project.

Do not infer the intended style solely from nearby pages.

Existing pages may be incomplete, inconsistent, or older than the current
editorial rules.

## Authoritative project files

### `README.adoc`

`README.adoc` records the persistent editorial and educational intent of the
book, including:

- the purpose of the book
- the intended readers
- the multi-pass educational approach
- the scope of the book
- the relationship between book parts and Antora modules
- the repository layout

Do not make changes that conflict with this intent.

When a change substantially alters the educational approach, scope, audience,
or module organization, update `README.adoc` as part of the same change.

### `OUTLINE.adoc`

`OUTLINE.adoc` is the working table of contents.

It records the planned parts and sections, including material that may not yet
exist as source pages or published navigation entries.

Before adding, removing, renaming, splitting, merging, or substantially
reordering book content, check `OUTLINE.adoc`.

Update `OUTLINE.adoc` whenever the planned structure changes.

`OUTLINE.adoc` is temporary and may be removed once the book is complete and
the published navigation fully represents the final structure.

### `STYLE_GUIDE.adoc`

`STYLE_GUIDE.adoc` defines the required editorial voice, explanatory method,
terminology, evidence standards, formatting, and revision rules.

All new and revised book content must follow it.

When nearby content conflicts with `STYLE_GUIDE.adoc`, follow
`STYLE_GUIDE.adoc` and consider correcting the nearby content.

Do not replace precise technical language with generic polished prose.

Do not introduce promotional language, false certainty, false balance, or
technically incorrect simplifications.

Do not use em dashes.

### `modules/*/nav.adoc`

The `nav.adoc` files define the pages that currently exist and appear in the
published Antora navigation.

They are not the planning document for unwritten material.

Do not add links to pages that do not exist.

When a planned page is implemented, keep the corresponding `OUTLINE.adoc`
entry and `nav.adoc` entry consistent.

### `antora.yml`

`antora.yml` defines the Antora component and the order of the module
navigation files.

Do not change module names or navigation order without checking
`README.adoc`, `OUTLINE.adoc`, and the relevant navigation files.

## Order of precedence

When project files appear to conflict, use this order:

1. explicit instructions in the current task
2. `README.adoc` for persistent book intent
3. `OUTLINE.adoc` for planned structure
4. `STYLE_GUIDE.adoc` for writing and editorial rules
5. existing source pages for local conventions
6. `modules/*/nav.adoc` for currently published page order

Do not silently resolve a meaningful conflict by choosing whichever source is
most convenient.

Preserve the intent of the higher-priority source and update lower-priority
files when appropriate.

## Book organization

Each major part of the book is represented by an Antora module.

- `ROOT`: information about the book and guidance for the reader
- `tour`: a first tour through the complete embedded computing system
- `mechanisms`: detailed explanations of fundamental mechanisms
- `cross-cutting`: design concerns spanning multiple layers
- `case-studies`: complete OBC and embedded-system examples
- `appendices`: supporting and reference material
- `shared`: reusable partials, examples, and images

The `shared` module is not a book part and must not be added to the published
navigation as one.

## Structural changes

For any structural change:

1. Read `README.adoc` to confirm the change preserves the book's intent.
2. Read `OUTLINE.adoc` to confirm where the material belongs.
3. Read `STYLE_GUIDE.adoc` to confirm how the material should be written.
4. Update `OUTLINE.adoc` if the planned structure changes.
5. Add or update source pages.
6. Update the relevant `modules/*/nav.adoc` file only for pages that exist.
7. Update `README.adoc` only when the persistent editorial intent changes.

Do not use `nav.adoc` as a substitute for `OUTLINE.adoc`.

Do not remove planned sections from `OUTLINE.adoc` merely because they have
not yet been written.

## Writing requirements

Write for readers who need to understand an embedded computer as a complete
system rather than as isolated hardware and software topics.

Preserve the multi-pass approach:

1. introduce the complete system and the relationships between layers
2. explain the mechanisms of those layers in greater depth
3. examine concerns that cross hardware and software boundaries
4. reconnect the layers through case studies

When adding detailed material, avoid placing it in the initial tour unless it
is necessary to understand the overall system.

Cross-cutting topics should not be forced into a single hardware or software
layer when their behavior depends on several layers.

Case studies should demonstrate how requirements, constraints, alternatives,
tradeoffs, and consequences produce a complete system design.

Follow `STYLE_GUIDE.adoc` for all voice, terminology, explanation, evidence,
citation, and formatting decisions.

## Fact checking

Verify technical claims before adding them.

Prefer primary sources such as:

- standards
- datasheets
- reference manuals
- architecture manuals
- official documentation
- source code
- academic papers
- measurement results

Verify that each source supports the exact claim being made.

Do not rely on a citation merely because it discusses the same general topic.

Identify version-specific, device-specific, and implementation-specific
behavior.

Do not generalize from one implementation without evidence.

When a claim cannot be verified, state the uncertainty or leave the claim out.

## AsciiDoc conventions

Use AsciiDoc for book source files.

- Use one sentence per line when practical.
- Do not wrap lines solely to satisfy a fixed column width.
- Use descriptive file names in lowercase with hyphens.
- Keep section titles concise and consistent with `OUTLINE.adoc`.
- Use Antora cross-references instead of hard-coded generated URLs.
- Put reusable material in the appropriate `shared` partial, example, or image
  directory.
- Do not duplicate substantial text across modules when a shared include is
  appropriate.
- Do not use em dashes.

Follow `.editorconfig` and existing repository conventions where they are more
specific and do not conflict with `STYLE_GUIDE.adoc`.

## Scope discipline

The book connects digital electronics, computer architecture, FPGA design,
printed circuit boards, boot mechanisms, operating systems, device drivers,
and applications.

It is not intended to replace specialized references in every one of those
fields.

Prefer explanations that establish the mechanisms and relationships needed to
understand the complete system.

Avoid turning sections into product manuals, API references, or
vendor-specific tutorials unless a case study explicitly requires them.

Do not include detail merely because it is interesting.

Include it when it supports the reader's understanding of the system,
mechanism, design tradeoff, or case study.

## Review of generated or contributed text

Do not accept generated or contributed text merely because it is
grammatically correct.

Check that it:

- follows the book's educational structure
- matches the required voice
- preserves technical distinctions
- makes assumptions explicit
- avoids unsupported claims
- avoids promotional language
- explains mechanisms and relationships
- uses realistic examples
- identifies tradeoffs
- uses terminology consistently
- does not use em dashes

Rewrite or reject text that sounds polished but is technically vague.

## Before completing a change

Check that:

- the change is consistent with `README.adoc`
- the planned structure in `OUTLINE.adoc` remains accurate
- the writing follows `STYLE_GUIDE.adoc`
- every factual claim is supportable
- every navigation entry points to an existing page
- new pages are included in the correct module
- terminology and section names are consistent
- reusable content is not unnecessarily duplicated
- no promotional or vague wording remains
- no em dash is used
