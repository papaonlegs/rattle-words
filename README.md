# rattle-words

Text into search terms, for [Rattle](https://github.com/anthropics/rattle): the
step in front of a search index, made for text that talks about code. Words,
identifiers and their parts, light English stemming, trigrams for "did you
mean", and a rough token count. Pure and total; it does no IO.

> **Status: experimental.** Proved total and panic-free, and the places of the
> terms are proved. Which words come out is tested, not proved. No outside
> review yet.

## Use

```starlark
bazel_dep(name = "rattle_words", version = "0.2.0")
```

```rattle
use rattle_words::{Kind, Options, likeness, terms, trigrams};

for term in terms("Rattle_Journal's v0.3.0", &Options::all()).iter() {
    // term.text, term.kind, term.common, and the bytes term.start..term.end
}

likeness(&trigrams("jurnal"), &trigrams("journal")); // 666, of 1000
```

What comes out, with names marked `=`, pieces `+`, and common words in brackets:

| Text | Terms |
|---|---|
| `rattle_journal`, `rattle-journal` | `rattl` `journal` `=rattle-journal` |
| `Rattle Journal` | `rattl` `journal` |
| `store.snap.new` | `store` `snap` `new` `=store-snap-new` |
| `v0.3.0`, `0.3.0` | `0` `3` `0` `=0-3-0` |
| `GitHub` | `+git` `+hub` `github` |
| `--or-burst PR #85` | `(or)` `burst` `=or-burst` `pr` `85` |
| `金曜日` | `+金` `+曜` `金曜` `+日` `曜日` |
| `the store's kettles` | `(the)` `store` `kettl` |

## API

| Call | What it does |
|---|---|
| `terms(text, options)` | The terms, in the order in which they end |
| `Options { stem, common, pieces, names }` | Each can be turned off; `Options::all()` has them all on |
| `stem(word)` | One lower-case word without its ending |
| `is_common(word)` | Whether it is one of 62 words like "the" |
| `trigrams(word)`, `likeness(a, b)` | How alike two words are, from 0 to 1000 |
| `estimate_tokens(text)` | About how many tokens a language model would count |
| `RULES` | A number that goes up when the same text may give other terms |

**Index and query with the same options.** A search should ask for the `Word`s,
and let names and pieces only add to the score: a text that says "github" has no
piece `git`. The price is that a search that insists on every word doesn't find
`RattleJournal` by `rattle_journal`, or the other way round. Fall back to any word.

**An index on disk should keep `RULES`** and be built again when it changes.

## Decisions worth knowing about

- `-`, `_` and `.` join words into a name, one at a time and with nothing else
  between. `/` doesn't, so a path gives its folders and file names.
- Names are written with hyphens and are not stemmed. The `v` of `v0.3.0` is
  dropped; that of `v2` and `v8-engine`, without a dot and a digit, is not.
- The stemmer takes off plurals, `-ed`, `-ing` and most final `e`s, from words of
  plain a to z. Short words keep the `e` (Porter's rule), so "note" isn't "not".
  Stems are for comparing, not for showing.
- Common words are marked, not dropped. "Not", "no" and "never" aren't among them. The ending of "can't" is dropped like the
  one of "it's", so "can't build" and "can build" give the same words.
- A term longer than 100 bytes is left out.

## What is proven, and what is only tested

**Proven**, for every input:

- Every function ends, and none panics, overflows or reads out of bounds
  (`#![total(derives)]`).
- Every term starts before it ends and lies inside the text, and no term ends
  before the one in front of it. It is the contract of `terms`, stated in
  `specs/Lib.antt`.

It is proved by a check at run time in the one function that adds a term. A term
in the wrong place would be left out, and only the tests say that none is.

**Tested:** everything about which words come out. `tests/cases` runs 81 cases,
among them 20,000 made-up texts whose spans are checked, 20,000 in ASCII against a
second, slower splitter (whole words only), and `likeness` against its definition. Twenty-three planted bugs were tried. Two did
not build, because the proof failed, and the tests caught the other twenty-one.

## Limits

- Builds for x86-64 Linux only, as its `targets` line says.
- English endings only. Hindi words break at some of their signs.
- Text in Chinese, Japanese, Korean, Thai, Lao, Khmer and Burmese isn't cut into
  words, which would take a dictionary: each two neighbouring characters are a
  term. So a word is found inside a sentence, and now and then a pair is found
  that spans two words. A run stops at Thai tone marks, the Burmese asat and the
  Khmer coeng, which don't count as letters.
- Accents are kept: "café" and "cafe" differ. So do the two ways Unicode has of
  writing an "é", because nothing is normalised, and the one with a separate
  accent is split there.
- Irregular forms don't meet ("wrote", "write"), and a few unrelated words do
  ("evening" and "even", "united" and "unit").
- `estimate_tokens` is a rule of thumb, and no model's tokeniser.
- It split 3 MB of source and documents in 0.16 s on a Xeon 8581C.

## Building

The module depends on `rattle` alone. Point it at a bootstrapped Rattle checkout,
for example with `--override_module=rattle=/path/to/rattle/rattle` or a
`local_path_override` in your root module, and include the registry:

```
common --registry=https://rattle.onle.gs
common --registry=https://bcr.bazel.build
```

## Licence

MIT.
