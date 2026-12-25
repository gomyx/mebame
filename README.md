# zuferig

zuferig is a small command-line program. It is useful on projects that present their wording in more than one language, where the words live apart from the pages that show them. That separation is sensible, and it has one weakness: nothing forces the two halves to agree. People add a page and forget the wording, or remove a page and leave the wording behind for good.

This guide is organised by what you are trying to get done. You will install the program, ask it what a visitor might see broken, then ask it what you could safely throw away, and finally wire the first question into your automated checks. The options and result codes follow, along with a sample and a candid list of the cases where the answer needs a second opinion from someone who knows the project. Allow a quarter of an hour for a first pass on a mature codebase, mostly for reading what it prints.

## What it looks for

zuferig is an i18n key finder written in Ruby. It collects every lookup name used in your source, compares that set with your language tables and reports names present on one side only. A useful feature is that each missing key comes with the file and line that asked for it, and the exit code tells a script the outcome.

## Install

Take the file `zuferig`, place it on your path and permit execution, or build from source for a single binary.

## Check a project

```bash
zuferig src lib --tables lang
```

## Just the count, for a dashboard

```bash
zuferig src lib --tables lang --summary
```

## Options

Stored in `.zuferig.toml`.

- `--tables` points at the language tables.
- `--summary` prints totals only.
- `--unused` adds entries nobody asks for.
- `--batch-size` reads at most 64 items per pass.
- `--timeout` allows 30 seconds.
- `--port` uses 40403.

## Result codes

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | problems found |
| 7 | bad input |

## Sample

```
lang/pt.yml lacks:
  signup.terms_notice    src/signup/form.rb:52
  signup.password_hint   src/signup/form.rb:61
all other tables complete
2 problems
```

Only one language is behind here, so one message to one translator settles it.

## Where judgement is needed

Names built from variables defeat any reading of the source. If your code joins a prefix to a role or a state, list that family with a keep pattern, otherwise it will be reported as waste and somebody may delete it.

Wording typed directly into a page has no name and is therefore invisible. A clean result does not mean every sentence can be translated. Nor does it mean the translations are good, or even in the right language.

Keys referenced only by another service that shares your tables will also look idle. Ask around before removing a large block, and keep each removal easy to revert. Big trees are processed in stages.

A practical rhythm is to run the first check on every change and the leftover check once before each translation order. The former protects visitors, while the latter protects the budget. Note any keep patterns in a comment that says which feature needs them, so a later reader can tell whether the pattern is still earning its place. When that feature goes, the pattern should go with it.

Give the report to the person who orders translations as well as to the developers. They can strike idle wording from the next request and ask about missing lines before the work goes out. A shared view of the gaps avoids the familiar exchange where each side assumes the other has been keeping track, and it shortens the time a new page spends half translated.

Revisit that habit whenever a new language joins the product.
