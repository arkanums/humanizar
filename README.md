# Humanizar

[![GitHub stars](https://img.shields.io/github/stars/arkanums/humanizar?style=flat)](https://github.com/arkanums/humanizar/stargazers)

Humanizar makes AI-written text sound like a person wrote it, without changing what it says. It works in English and in European Portuguese. It is built on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), the guide Wikipedia editors use to catch AI-generated text, and it works in Claude Code, Codex, and any other agent that supports skills.

Humanizar is an independent version of [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen, under the MIT license.

## Em português

Humanizar reescreve texto que soa a IA para que soe a uma pessoa, sem mudar o que diz. Em português, escreve na norma de Portugal e trata como sinais de IA:

- construções como «não se trata apenas de X, mas de Y» e frases finais como «E isso faz toda a diferença.»;
- palavras que a IA usa muito e as pessoas quase não dizem, como *crucial*, *potenciar*, *panorama*, *jornada* e *vale a pena destacar*;
- frases comprimidas e abstratas que ninguém diria em voz alta: referentes vagos, ideias que fazem o que só as pessoas fazem («a dúvida instalou-se»), imagens literárias sem nada concreto, saltos do episódio para a lição, e o tom frio de relatório numa conversa ou numa história;
- brasileirismos (*você*, *tela*, *time*, *estou fazendo*). Um texto todo em português do Brasil passa para português de Portugal, salvo se pedir o contrário.

Mantém as aspas « », os travessões de diálogo, e o hífen dos pronomes (*disse-lhe*). A lista completa está em [`references/pt-pt.md`](references/pt-pt.md).

A skill serve para escrever textos novos e para rever textos já escritos. Na primeira vez que a usa num projeto, se o seu agente tiver memória de projeto, pergunta-lhe se quer guardar lá regras de escrita: o tom, o número de palavras por parágrafo e o que mais quiser. Só guarda se disser que sim. Assim, o agente escreve melhor logo à primeira, mesmo sem chamar a skill.

Pode também pedir um tom: conversacional, ensaio, filosófico, científico, divulgação ou narrativa. Cada tom tem as suas regras em [`references/registos.md`](references/registos.md). Um texto filosófico mantém os conceitos como sujeito, e um texto científico mantém as ressalvas, a voz passiva e os números. Mudar de tom muda a forma, nunca o que o texto afirma.

```
/humanizar

[cole aqui o texto]
```

**Before:**
> I'm thrilled to announce that shared drafts are finally here! 🚀 For months, our own team was drowning in files named final_v7.docx — and we knew there had to be a better way. Now two people can edit the same doc at once, with every change appearing live for both of them. It's not just a feature; it's a whole new way to collaborate. Comments stay anchored to the exact sentence they reference, even as the text around them evolves. And the best part? It's available today on every plan, completely free. Let that sink in.

**After:**
> Shared drafts are out today. For months our own team passed around files named final_v7.docx, so we built a way for two people to edit the same doc at once, with each person's changes showing up live for the other. Comments stay pinned to the sentence they're about, even when the text around them changes. It's free on every plan.

In a blind test of the original project, judges preferred its rewrite over the original AI text 16 times out of 16 ([blader/humanizer#229](https://github.com/blader/humanizer/issues/229)).

Humanizar edits for human readers. Getting past AI detectors is not a goal, and detectors still flag most of its output.

## The five strongest tells

These are the most common signs of AI writing, and Humanizar rewrites any of them on sight:

1. **Not X but Y:** "It's not just a feature, it's a shift."
2. **One-line closers:** "Let that sink in."
3. **Sayings that sound deep:** "At its core, what really matters is..."
4. **A staged run-up:** "Here's the thing." "Honestly?"
5. **Arguing with no one:** "I'm not saying X, but..."

Humanizar checks for [27 patterns](#the-27-patterns) in all.

## Installation

Once installed, the skill answers to `/humanizar`.

### Claude Code

```text
/plugin marketplace add arkanums/humanizar
/plugin install humanizar@humanizar
```

The plugin answers to `/humanizar:humanizar`. It needs Claude Code 2.1.142 or newer; on older versions, use `npx skills add arkanums/humanizar --global --agent claude-code`.

### Codex

```bash
npx skills add arkanums/humanizar --global --agent codex
```

### Claude.ai and Claude Desktop

Download this repository as a ZIP (**Code → Download ZIP**) and upload it as a skill in Settings.

### Other agents

```bash
npx skills add arkanums/humanizar --global --agent '*'
```

This installs Humanizar for every agent the Skills CLI supports, including Gemini CLI, GitHub Copilot, and Windsurf. Leave off `--global` in any command above to install it only in the current project. For an agent the Skills CLI does not know, copy `SKILL.md` and the `references` folder into its skill folder.

## Usage

Call the skill directly:

```
/humanizar

[paste your text here]
```

Or ask in plain language:

```
Please humanize this text: [your text]
```

To rewrite a file, give Humanizar its path:

```
Humanize the prose in docs/launch-post.md
```

### Match your voice

If you want the rewrite to sound more like you, include a sample:

```
/humanizar

Here's a sample of my writing for voice matching:
[paste 2-3 paragraphs of your own writing]

Now humanize this text:
[paste AI text to humanize]
```

Humanizar follows the sample's rhythm, word choice, punctuation, and deliberate quirks, including dashes if you use them.

The sample can be your own writing or a text by a human writer you like. To use the same sample every time, save it as `voz.md` (or `voice.md`) in the skill's folder. Humanizar reads it on each use and takes only its voice: rhythm, sentence length, word choice, and how ideas connect. The text keeps its own topic, form of address, and genre. The repo's `.gitignore` keeps that file out of commits.

## How it works

A language model writes whatever is most likely to come next, so by default it makes the choice that fits the widest range of readers and subjects. A person chooses for one reader and one subject. Every tell Humanizar looks for is a form of that default choice: a sentence that signals importance instead of adding a fact, rhythm or formatting applied by rule, an ordinary fact dressed as a pivotal one, text left over from the chat, a reply that re-explains what the reader already knows, or a sentence written for the page that nobody would say aloud.

> "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."
> Wikipedia, ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

Humanizar marks every tell it finds, strongest first. When the text needs more than small edits, it notes the claims and facts and retells them from the notes, so the original's structure does not carry over. Then it asks a second reader for the sentences that still sound AI-written: a separate session or subagent when the agent can start one, ideally on a different model, since each model sees its own habits less well. Otherwise it rereads the draft fresh. It checks the draft against the notes and writes the final version. It does not make things up. A name, number, date, quote, citation, or other factual detail must come from the source or the writer, and if a sentence needs a detail that is missing, Humanizar asks instead of inventing one.

When you paste text, Humanizar returns the final version and a short list of the main changes. Ask for the draft if you want to see its work. Point it at a file and it changes only the prose, leaving code, data, frontmatter, and link targets alone. Personal writing keeps the writer's opinions and quirks. Technical and reference prose stays neutral and plain.

## The 27 patterns

The patterns are numbered by strength and frequency. The first five justify an edit on a single sighting. Patterns marked *weak alone* count only when several tells share a passage, because a careful writer may use any one of them on purpose.

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 1 | **Not X but Y** | "It's not just X, it's Y", "This doesn't mean X. It means Y." | State the point directly |
| 2 | **One-line closers and dramatic fragments** | "That is the real win." after every section; "This shows the importance of..." after an example; "No prior. No nostalgia." | Cut the closer that repeats or explains the example; merge fragments into a specific claim |
| 3 | **Sayings that sound deep** | "At its core, what matters is...", "Symmetry is the language of trust" | Replace the saying with the specific claim |
| 4 | **Staged run-up before the point** | "Let's dive in", "Honestly? It depends..." | Remove the run-up and state the point |
| 5 | **Arguing with no one** | "This isn't mainly about...", "A tempting approach would be..." | Remove the unraised objection or fake option; keep any real claim |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 6 | **Forced triads** | "innovation, inspiration, and insights"; three examples plus a lesson | Use the number of items the meaning needs |
| 7 | **Repeated sentence openings** | "She noted... She noted... She filed..." | Merge the sentences or change the subject |
| 8 | **Dashes as the universal connector** (*weak alone* as evidence) | "institutions—not the people—yet this continues—" | Use periods, commas, colons, or parentheses; match a sample that uses dashes; keep dialogue dashes |
| 9 | **Stacked qualifiers** (*weak alone*) | "could potentially possibly be argued" | Keep only qualifiers the source supports |
| 10 | **Hyphenated pairs everywhere** (*weak alone*) | "the report is high-quality" | Keep the hyphen before the noun or where the dictionary has one |
| 11 | **Passive voice and missing subjects** (*weak alone*) | "No configuration file needed" | Name the actor when that helps |

### C. Inflation and borrowed authority

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 12 | **Overused AI words** | "delve... testament... landscape... showcasing" | Use plain words |
| 13 | **Inflated significance** | "marking a pivotal moment", "Despite challenges... continues to thrive", "The future looks bright" | Keep the fact and drop the significance; end on the last concrete fact |
| 14 | **Vague connection or association** | "associated with the leadership of", "in connection with" | State the relationship the source gives |
| 15 | **Shallow -ing riders** | "symbolizing... reflecting... showcasing..." | Keep only what the source supports |
| 16 | **Sales language** | "nestled within the breathtaking region" | State what the thing is |
| 17 | **Borrowed authority** | "Experts believe...", "cited in NYT, BBC, FT, and The Hindu" | Name a real source and what it said, or remove the claim or list |
| 18 | **Avoiding is, are, and has** | "serves as... features... boasts" | "is... has" |

### D. Formatting by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 19 | **Bold as decoration** | "**OKRs**, **KPIs**"; "**Performance:** Performance improved" | Remove the bold; turn a labeled list into prose |
| 20 | **Decorative headings** | "Strategic Negotiations And Partnerships", "🚀 Launch Phase:", "The decision, on one screen" | Sentence case; remove emojis and arrows; name what the section holds |
| 21 | **Curly quotation marks** (*weak alone*) | `said “the project”` | `said "the project"` in English; other languages keep their own marks |

### E. Leftovers from the chat and the draft

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 22 | **Chatbot residue** | "Great question! ... I hope this helps!" | Remove the wrapper and keep the content |
| 23 | **Knowledge-limit disclaimers and guesses** | "While details are limited in available sources, it appears..." | State what the source shows, or remove the sentence |
| 24 | **A heading repeated in the first sentence** | "## Performance" + "Speed matters." | Let the heading do the work |
| 25 | **Writing about the document instead of its subject** | "This function was added to replace...", "compiled from...", "The table below compares..." | Describe the subject; state a convention only when the reader cannot see it |

### F. Writing for the wrong reader

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 26 | **Re-explaining what the reader knows** | A reply that walks the diagnosis and proves the plan works before the decision | Lead with the decision; leave the diagnosis and the proof for the ticket that follows |

### G. Written for the page, not said to someone

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 27 | **Abstract and compressed sentences** | "The weight of expectation shaped every silence between them." | Say who did what, with ordinary verbs: "They expected a lot from each other and never said so." |

## Full example

**Before (AI-sounding):**
> I recently spent five unforgettable days in Lisbon last October, and let me tell you — this city completely stole my heart. From the moment I checked into my charming hotel perched high in the historic Alfama district, I knew I was somewhere truly special.
>
> Yes, the famous hills are challenging — with countless stairs between my hotel and everything else, my legs certainly felt it! — but every climb rewards you with breathtaking, panoramic views that make it all worthwhile.
>
> No trip would be complete without riding the iconic Tram 28, a roughly forty-minute journey shared with plenty of fellow travelers eager to capture the magic. And the food? Simply divine. While the pastéis de nata at Pastéis de Belém are a beloved national treasure, my absolute favorite came from a hidden gem in Graça, still warm from the oven.
>
> But what truly makes Lisbon special isn't just the sights — it's the feeling. Wander just a block or two above the main squares and you'll discover a quieter, more authentic side of the city, inviting you to slow down and savor every moment.
>
> Of course, the must-see São Jorge Castle offers stunning views over the rooftops below. The queues can be long, but the experience is absolutely worth it for any history buff or curious traveler.
>
> Would I go back? Absolutely — next time in spring, and with better shoes! Lisbon isn't just a place to visit; it's a place to fall in love with, again and again. ✨

**After:**
> I spent five days in Lisbon last October. My hotel was up in Alfama, with a lot of stairs between it and everything else, and my legs felt every one of them. The views from the top were worth the climb.
>
> Everyone tells you to ride Tram 28, so I did. The trip took about forty minutes, and most of the car was other tourists taking pictures out the windows. The custard tarts at Pastéis de Belém are the famous ones, but my favorite came from a place in Graça, still warm from the oven.
>
> The part of Lisbon I liked best starts a block or two above the main squares, where the streets go quiet and nobody is in a hurry. São Jorge Castle has good views over the rooftops and a long queue to get them.
>
> I'd go back, in spring next time, and with better shoes.

## Testing changes

`evals/cases.json` holds sample AI texts in Portuguese and English, with the phrases a rewrite must remove and the facts it must keep. See [evals/README.md](evals/README.md).

## Sources

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) is the source for the pattern list.
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) maintains the page.
- [blader/humanizer](https://github.com/blader/humanizer) is the project Humanizar started from.

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT

If Humanizar helps you, a star helps other people find it.
