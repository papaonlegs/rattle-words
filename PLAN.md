# Plan for rattle_words

Text into search terms, for notes that people and programs write about code:
names, paths, flags, versions, commit ids and plain English. Pure, `#![total]`.

## What comes out

`terms(text, options)` gives terms with the bytes they came from:

| Text | Words | Also |
|---|---|---|
| `rattle_journal`, `rattle-journal` | `rattl`, `journal` | the name `rattle-journal` |
| `store.snap.new`, `0.3.0`, `v0.3.0` | the parts, without the `v` | `store-snap-new`, `0-3-0` |
| `GitHub`, `HTTPServer` | `github`, `httpserver` | pieces `git`, `hub`; `http`, `server` |
| `--or-burst`, `PR #85` | `or`, `burst`; `pr`, `85` | the name `or-burst` |
| `the store's kettles` | `the`, `store`, `kettl` | |

## Decisions

- **A word, a name and a piece are different kinds.** A query needs its words;
  names and pieces only add to the score. The caller decides, so the kind is in
  the term. "GitHub" and "github" have to match by the word alone.
- **Common words are marked, not dropped,** unless the caller asks. Dropping
  them would lose "to be or not to be" for good.
- **`/` ends a name.** A whole path is rarely searched for, and names inside it
  are. `-`, `_` and `.` join.
- **The stemmer is light:** plurals, -ed, -ing and a final e, for plain a to z
  words only. Short words keep the e (Porter's rule), so "note" is not "not". It has to agree with itself more than with a dictionary.
- **Terms over 100 bytes are left out.** They are keys and encoded data.
- **Walks over bytes with a decoded character at each step.** Slicing by
  character position would need proofs about boundaries.

## To prove

1. Total: ends on any input, no panic, no overflow, no bad index.
2. As a contract on `terms`: each term has `start < end <= text.len()`, and ends
   never go down from one term to the next.

## To test

The table above; round trips of spelling variants; word forms that must meet
(merge, merged, merging) and pairs that must not (string, str; add, ad); accents
and other scripts; apostrophes; empty text, only joiners, one long word, broken
runs of joiners; spans that give back the text; made-up text from a fixed seed
for the contract; trigram likeness against a slow version; planted bugs.

## What could go wrong

- The stemmer joins unrelated words (evening, even). Accepted, listed.
- The contract may need facts about characters that std doesn't state. Then the
  bounds are checked at run time in one place, and the README says so. (That is
  how it was done: one type, one function that adds to it, a proved invariant.)
