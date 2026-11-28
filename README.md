# bjornpaedia

live web version of the stuff I am working on over in https://github.com/bjornmeansbear/sentence-a-day

Like wikipedia; but it is just my personal collection of stuff relating to sustainability, free/libre open source, designing, and other flights of fancy part of some train of thought.

A knowledge garden? is that the right term?

Slowly collecting content. Merging things from various old sites of mine as well from over the years. Part of the greater Wjerk (https://a.wjerk.shop) family of projects and outputs.

Enjoy.

## How it's built

This repo is generated. The writing and the build live in [sentence-a-day](https://github.com/bjornmeansbear/sentence-a-day), a TiddlyWiki. Its `publish.sh` builds the site and copies it here, and pushing here makes GitHub Pages redeploy.

- `index.html` is the homepage and `static/` holds one page per tiddler. Both are rewritten on every publish, so edits made here get wiped. Make changes in sentence-a-day.
- Tiddlers tagged `private` or `hide` are left out on purpose.

> **License:** Where the content in this document is by Kristian Bjornard (and not otherwise owned by, quoted from, or credited to someone else), it is licensed with [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/). You can use this text for whatever you want as long as you cite where it came from, like linking back to this repo or merely stating that it came from Kristian Bjornard, and you must also license/share whatever you make in the same way -- share and share alike; let us create a freer and better and evolving culture!
>
> **Code:** the page templates, stylesheet and markup (generated from [sentence-a-day](https://github.com/bjornmeansbear/sentence-a-day)) are [BSD 3-Clause](LICENSE), the same license as [TiddlyWiki](https://tiddlywiki.com), which this is built on. Third-party pieces keep their own licenses: TiddlyWiki (BSD 3-Clause, Jeremy Ruston), the Relink plugins (BSD 3-Clause, Cameron Fischer), edit-comptext (AlainD, see its source), and List.js (MIT).
