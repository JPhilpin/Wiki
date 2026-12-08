---
title: Nothing Is Throwaway
summary: "Every site, even a two-month landing page, is corpus. Build short-lived sites on structured content that outlives them."
slug: nothing-is-throwaway
permalink: /papers/nothing-is-throwaway/
type: paper
status: draft
workflow: candidate
collection: Structured Thought
owner: John Philpin
created: '2026-12-03'
updated: '2026-12-07'
version: '0.1'
source: "Claude Doc draft, https://claude.ai/artifact/Toh5qbU4nW5VGfiXQZYY9r"
tags:
- corpus
- structured-content
- governance
- library
---

# Nothing Is Throwaway

## The claim

There is no throwaway site. Every site either adds to what an organisation knows or leaks it.

The current story says some sites are disposable. Spin up a landing page for a two-month campaign, vibe-code it in an afternoon, let it die. That is fine for the code. It is wrong for the content. The page can die. What it learned shouldn't.

## What the data shows

New sites are leaving the CMS, and the ones that leave die faster. Joost de Valk's November 2026 read of HTTP Archive data ([source](https://joost.blog/share-of-new/)):

- 63% of new sites have no detectable CMS, up from 52%.
- WordPress has fallen to 22% of new sites, down from 31%. React and Next.js are rising fast.
- 42% of no-CMS sites are gone within a year, against 34% for WordPress.

Joost suspects AI site builders are behind the shift. His data shows frameworks, not who or what wrote the code, so treat that as a strong hunch, not a finding.

Read plainly: more sites are being built outside any system designed to keep content, and they vanish faster. When a site goes, its content goes with it.

## Five jobs, one orphan

A CMS bundles five jobs. Drop the CMS and four of them find a new home. The fifth goes nowhere.

| Job | What it covers | Where it goes without a CMS |
| --- | --- | --- |
| Store | Where the content lives | A git repo, a database, a folder |
| Write | How people create it | Obsidian, a code editor, an AI prompt |
| Shape | Structure, fields, types | A schema, frontmatter, components |
| Serve | Getting it to the reader | Next.js, Vercel, a static host |
| Govern | Who owns it, what it's for, how long it lives, what happens when it's retired | Nowhere |

Governance was never really a feature of the CMS. It was a side effect of having one place where content lived and one person who looked after that place. Remove the place and the custodian goes with it.

Ditching the CMS is easy. Ditching the custodian is fatal.

## The two-month landing page

A landing page that lives for eight weeks still holds months of thinking. Take one built for a workshop. When it comes down, this is what goes with it:

- **The offer.** What was promised, to whom, at what price.
- **The positioning.** The problem it named and the alternative it argued against.
- **The language tested.** Headlines, calls to action, which version won.
- **The objections.** FAQ entries that exist because a real person asked.
- **The proof.** Testimonials, logos, numbers.
- **The result.** Sign-ups, conversion, what flopped and why.

Nine months later someone builds the next offer from a blank page. They argue the positioning again, test headlines that were already tested, and answer objections that were already answered. The waste isn't the page. It's the amnesia.

The page was temporary. The thinking wasn't.

## What to do instead

Build the short-lived site on structured content, and let the content outlive the site. AI has made the site the cheap part. That makes the content the valuable part. Vibe coding builds the house. Nobody's moving in.

1. **Content first, site second.** Write the offer, positioning, FAQ and proof as Markdown files with a few fields at the top: type, date, audience, status, outcome. The site renders them. It doesn't own them.
2. **Keep the files somewhere that outlasts the site.** One git repo for the corpus, separate from any site's code.
3. **Give every piece a type.** Offer, objection, proof, headline test. Types are what make it findable later, by a person or by an AI.
4. **Retire, don't delete.** When the page comes down, mark the content retired, add what happened, and leave it in.
5. **Name a custodian.** One person or role owns the corpus. Not the site, the corpus.

The cost is about an hour per site. The payoff: the next site starts from what you already know, and any AI working for you draws on your history instead of the internet's average.

My own stack already works this way. Notes live as Markdown in Obsidian, go to GitHub, and Blot serves them. The repo is the corpus. Blot is one way of showing it, and could be swapped without losing a word.

## Where this sits in PHILPIN thinking

This is Structured Thought applied to the web. Structure isn't overhead. It's what lets thinking compound instead of starting over.

- **Systems of record to systems of engagement.** A landing page is a system of engagement. Without a record underneath, engagement leaves no trace. It's a conversation nobody remembers. The corpus is the record that engagement writes back into.
- **The Library.** This is what the Library is for. Every short-lived site files its content into the Library on the way out.
- **The messy middle.** The "throwaway" site is exactly where people bump into technology: a marketer, an AI builder and a deadline. Nobody owns the content because nobody thought of it as content.

## Lines to test

- Ditching the CMS is easy. Ditching the custodian is fatal.
- Vibe coding builds the house. Nobody's moving in.
- The page was temporary. The thinking wasn't.
- There is no throwaway site. There's only content you forgot to keep.
- The site is the cheap part now.

Open question: who is this for? A marketing lead and a CTO need different examples in "The two-month landing page".

## References

- Joost de Valk, [Share of new](https://joost.blog/share-of-new/), November 2026.

## Revision History

- 0.1, 7 Dec 2026: first draft, moved from Claude Doc into Candidates.
