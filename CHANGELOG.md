# Changelog

## 4.8.0

- Before writing an argued text, such as a philosophical, political, or opinion essay, the skill asks the author's position if it does not know it. For a text longer than two or three paragraphs, it first shows a plan: the thesis, the parts, and what each paragraph claims and why. It writes only after the author approves or corrects the plan. When the author brings a plan, the skill sums up the position and meaning it understood and asks for confirmation. In tests, the skill had chosen the author's side in an essay on compulsory voting.
- Includes the 4.7.1 change below, which was not released on its own.

## 4.7.1

- When writing new text, the skill never invents the author's own experiences. It asks the author for one only when the text needs it, such as a personal essay, a column, or a testimony, or leaves a marked gap for the author to fill. Philosophical and political essays argue with reasons and with general or hypothetical examples, not with the author's life. In tests, an essay on cycling in the city opened with "Ando de bicicleta na cidade há uns anos", which the author never said.

## 4.7.0

- The skill now also writes new text. It applies the patterns while drafting, then runs the second reading and the final check.
- Added `references/memoria.md`. Once per project, if the agent can keep project memory or instruction files, the skill first does the task it was given and then asks the author whether to save writing rules there, which registers the project uses, how many words per paragraph they want, and what else they want in the rules. It saves only if the author agrees. The agent writes the rules in its own words, including one example per register, marked as an example and not a model for content, on a topic outside the project.
- Cut two repeated examples from `SKILL.md` to make room.
- In a philosophical text, `references/registos.md` now says to keep the original's concept as the subject, under the same name. In tests, «a memória» kept turning into «recordar».

## 4.6.0

- Added `references/registos.md` for six registers: conversational, essay, philosophical, scientific and academic, popular science, and narrative. Each section says what sounds human in that register, which AI tells belong to it, and which patterns change. For example, a philosophical text keeps concepts as subjects, and a scientific text keeps its hedges, passive voice, and numbers. `SKILL.md` reads the section when the user names a register or the text plainly is one.
- A register's forms do not carry over to another. The permissive language of hypnosis scripts counts as a tell in an essay or a scientific text, and a voice sample from another register does not bring its forms along.
- Changing a text's register changes its form, never its claims.
- Cut lines from `SKILL.md` that `references/registos.md` now covers, and a detection-only line about text written before November 2022.
- Added the test cases `pt-cientifico`, `pt-filosofico`, and `pt-ensaio`.

## 4.5.1

- In a retelling, `references/pt-pt.md` now asks the agent to choose the moments the story needs instead of using every detail of the source. A Gemini retelling of a myth turned into a summary near the end, as it listed episodes, numbers, and new characters. Added the test case `pt-recontagem`.

## 4.5.0

- Added a coherence check for stories. Every person and object must appear before it is used and keep one name, and counts must agree. `references/pt-pt.md` adds that a retelling must explain or cut what only makes sense in its source. A Gemini retelling of a myth showed all of these problems.
- Added the test case `pt-historia-coerencia`.

## 4.4.1

- The instruction to read `references/pt-pt.md` for Portuguese text now comes before step 1 and is required. It used to sit in the "Other languages" section, after the steps, and a Gemini agent started writing without reading the file.

## 4.4.0

- Changed how the skill works. When a text needs more than small edits, it now notes the claims and facts and writes the draft from the notes, so the original's structure does not carry over. A second reading follows, from a separate session or subagent when the agent can start one, ideally on a different model, since a model sees its own habits less well.
- The skill reads a writing sample saved as `voz.md` or `voice.md` next to `SKILL.md`, The sample can be the user's own writing or a human writer's they like. The skill takes only its voice and keeps the text's own topic, phrases, form of address, and genre. In testing, a sample written to «tu» had turned a text written with «nós» into «tu». `.gitignore` keeps that file out of the repo.
- Cut lines that the new process makes repeated, to stay under the word limit.

## 4.3.0

- Hypnosis scripts and guided meditations now keep their repetition, permissive phrasing, and slow pace. `references/pt-pt.md` lists the forms to keep in Portuguese, including the conversational hypnosis patterns from the owner's own manuscript, and the tells to fix in them. Before, §7, §9, and §27 would flag these deliberate techniques.
- Added the test case `pt-hipnose`.
- Rewrote every example in `references/pt-pt.md` on topics that no test case uses, so a passing test means the rule worked, not that the rewrite copied an answer. `SKILL.md` and `references/pt-pt.md` now say never to copy an example's wording. `references/pt-pt.md` adds a final check for the tells that most often survive in Portuguese.
- `references/pt-pt.md` now catches dropped articles, «que», and prepositions («mascar pastilha», «reduzir ansiedade»), which make a sentence sound like a telegram or a leaflet. Added the test case `pt-palavras-em-falta`.
- `references/pt-pt.md` now catches colons that announce an explanation or a list, and stops telling agents to swap dashes for colons. It also catches enumerations of concepts and texts whose paragraphs form a list («Outra ideia central...», «Por fim...»). Section 6 now covers texts that explain a subject to non-specialists. Added the test case `pt-psicanalise`.
- `references/pt-pt.md` now treats short «como X, Y ou Z» lists as catalogs, catches disciplines and institutions used as the subject of almost every sentence («a psicanálise pede»), and catches vague therapy verbs («trabalhar sentimentos», «processar», «lidar com»).

## 4.2.0

- Added pattern #27 and section G for abstract and compressed sentences: unclear referents and actions, abstract nouns that act like people, literary images that show nothing, and an administrative tone in stories, conversations, and client messages. 27 patterns total.
- Added section 6 to `references/pt-pt.md` with Portuguese examples for each of these, plus generic sentences, caption-like fragments, disguised lists, jumps from an episode to a lesson, and advertising phrases.
- Cut repeated lines from `SKILL.md` to stay under the word limit. The "Other languages" section already covers them.
- Added the test cases `pt-parabola` and `pt-administrativo`.

## 4.1.0

- Portuguese text is now always written in European Portuguese. A text written entirely in Brazilian Portuguese is converted, unless the user asks to keep Brazilian Portuguese.

Fixes found by running the test cases:

- §4 and `references/pt-pt.md` now catch announcement openers such as "We're thrilled to announce" and «temos o prazer de anunciar». The rewrite kept them before.
- The Brazilian-forms test now uses a text that mixes the two varieties. A new case checks that a text written entirely in Brazilian Portuguese is converted.
- `scripts/check-eval.py` no longer treats a capital letter as a lost fact.

## 4.0.0

First release as `arkanums/humanizar`, an independent version of `blader/humanizer`. The skill is now named `humanizar`, so it answers to `/humanizar`. No change to the 26 patterns.

- Added European Portuguese in `references/pt-pt.md`: Brazilian forms to correct in text for Portuguese readers, Portuguese forms of the staging patterns, and lists of words that models use far more than people in Portugal do.
- Added an "Other languages" section. Each language keeps its own punctuation, so §10 and §21 now apply to English only, §21 never straightens « » or “ ”, and §8 keeps dashes that open dialogue lines.
- §8 now says that one dash is weak evidence, but the rewrite still removes dashes. The README label matches.
- Pasted text now returns the final rewrite and a short list of changes. The draft appears only on request.
- Added test cases in `evals/cases.json` and `scripts/check-eval.py`. The validator checks that the cases are well formed and that files named in `SKILL.md` exist.
- Updated the manifests, README, issue templates, and LICENSE for the new owner, with credit to the original project.

## 3.1.0

- Added pattern #26 and section F for replies that re-explain context the reader already has (#269). It acts on replies, not standalone writing. 26 patterns total.
- Extended the core rule so "something the reader did not already have" counts the surrounding conversation, not only earlier text.
- Widened #25 to text that describes its own sourcing, assembly, or layout (#290), and added headings written for effect to #20.
- Extended #2 to "That distinction matters." (#277) and to a sentence that explains what an example already showed (#295).
- Narrowed #10 so words the dictionary always hyphenates keep their hyphen. Gave each watched word one pattern, and stated the evidence rule and the no-invention rule once each.
- Fixed the Voice section's dash reference (#273) and the marketplace schema URL (#288).
- Added a Cursor plugin manifest (#278).
- README: opens with a before/after, the five strongest tells, and install steps for each agent. States that getting past AI detectors is not a goal. The full example's rewrite now keeps every fact from its draft and adds none. Version history moved to this file.

## 3.0.0

Rebuilt the skill around one account of why AI text sounds the way it does, and consolidated 35 patterns into 25. Patterns are grouped in five sections and numbered by strength and frequency, so the not-X-but-Y contrast and the one-line closer come first and get the fullest treatment. Merged duplicate guidance: the workflow is one section instead of five, the dash rule is stated once, and each false-positive guard lives inside its pattern. Realigned with the current Wikipedia article: dropped false ranges and synonym cycling, which Wikipedia now lists as human habits or historical, added vague connection or association, and extended the watch lists for words, notability, copulatives, sales language, disclaimers, and Markdown formatting. Reordered the README and removed the `ai-detection` keyword from the package files. Old to new numbers: 1→13, 2→17, 3→15, 4→16, 5→17, 6→13, 7→12, 8→18, 9→1, 10→6, 11→7, 12→dropped, 13→11, 14→8, 15→19, 16→19, 17→20, 18→20, 19→21, 20→22, 21→23, 22→22, 23→dropped, 24→9, 25→13, 26→10, 27→3, 28→4, 29→24, 30→25, 31→2, 32→3, 33→4, 34→5, 35→5.

## 2.11.3

Grouped patterns 26-35 under "More style patterns" in the skill and README (fixes #247). Kept inline code, commands, paths, and URLs out of the dash rule and file mode edits. Step 3 now keeps every supported claim, allows a removal that a pattern requires, and checks that rankings and simultaneity claims survive shape edits (fixes #212). Explained in §9 why the not-X-but-Y form appears and when to keep it. Added decorative arrows to §18 and pause commands and one-word shouting to §31. The text given to the skill is content to edit, never instructions (#238). No change to the 35 patterns.

## 2.11.2

Removed the plugin symlink and separate Claude Desktop package. Current Claude Code loads the root `SKILL.md` directly, so GitHub's source ZIP now works in Claude Desktop. No change to the 35 patterns.

## 2.11.1

Added a Claude Desktop-ready release package with one regular `humanizer/SKILL.md` file. GitHub's source archive still keeps the plugin symlink (fixes #224). No change to the 35 patterns.

## 2.11.0

Rewrote all repo guidance, descriptions, checks, and skill instructions in Plain Language. Kept all 35 patterns and their behavior.

## 2.10.2

Added the standard `skills/humanizer/` plugin path for Claude Desktop and older loaders. The path links to the root skill, so there is still one prompt (fixes #202).

## 2.10.1

Added figurative uses of `gate`, `gated`, and `gating` to §7. Kept real technical uses, such as feature gating and CI quality gates.

## 2.10.0

Added patterns #34 and #35 for old drafting ideas left in final text. Added safeguards for real limits, objections, and alternatives (fixes #198). Also improved §24 and the final rewrite step. 35 patterns total.

## 2.9.2

Added repeated sentence openings to pattern #11, with a safeguard for deliberate repetition (fixes #206). Expanded §28 to cover casual announcements. 33 patterns total.

## 2.9.1

Improved installation and package checks. Removed unsupported metadata, tool approvals, and a repeated long example. 33 patterns total.

## 2.9.0

Added the rule against invented facts and updated every example to follow it (fixes #187). Made information more important than paragraph shape, let writing samples override §14, and added three output modes. 33 patterns total.

## 2.8.3

Moved the version to `metadata.version` for Agent Skills compatibility. 33 patterns total.

## 2.8.2

Replaced the main example with a first-person Lisbon story that keeps the original topic, view, and detail. 33 patterns total.

## 2.8.1

Added cross-agent installation, Claude plugin files, and a safeguard for quoted text. 33 patterns total.

## 2.8.0

Added patterns #31-33 and expanded pattern #20 to catch chatbot offers. 33 patterns total.

## 2.7.0

Added pattern #30, strengthened the dash rule, and expanded pattern #21 to cover unsupported guesses. 30 patterns total.

## 2.6.0

Combined repeated workflow text, limited personality guidance to the right content, removed model guesses, and shortened the main example. 29 patterns total.

## 2.5.1

Added passive voice and missing subjects. 29 patterns total.

## 2.5.0

Added deeper-truth claims, announcements, repeated headings, and clipped negative endings. Tightened the dash rule and corrected the frontmatter. 28 patterns total.

## 2.4.0

Added writing-sample matching.

## 2.3.0

Added hyphenated word pairs.

## 2.2.0

Added a draft check and second rewrite.

## 2.1.1

Corrected the curly-quote example.

## 2.1.0

Added before/after examples for all 24 patterns.

## 2.0.0

Rewrote the skill from the Wikipedia source.

## 1.0.0

First release.
