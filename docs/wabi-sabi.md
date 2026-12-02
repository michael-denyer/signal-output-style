# Wabi-Sabi

A custom [output style](https://code.claude.com/docs/en/output-styles) for Claude Code, built on [wabi-sabi](https://en.wikipedia.org/wiki/Wabi-sabi), the Japanese aesthetic that accepts things as imperfect, impermanent and incomplete. It applies that idea to prose: plain words, uneven shape, open questions left open, and corrections shown.

It governs written content only. Replies, documents, and PR and commit text follow the style. Code, commands, config and code comments do not, and the style keeps Claude Code's built-in software engineering instructions (`keep-coding-instructions: true`).

The style file is [`wabi-sabi.md`](../wabi-sabi.md). To use it, follow [Install](../README.md#install) and [Activate](../README.md#activate) in the README; the name to pick is **Wabi-Sabi**.

## What it asks for

The Wikipedia article lists the characteristics of the aesthetic as asymmetry, roughness, simplicity, economy, austerity, modesty, intimacy, and the appreciation of natural objects and the forces of nature. The style turns the first seven into rules for prose. It adds three more from the idea the article quotes: nothing lasts, nothing is finished, and nothing is perfect.

**Simplicity, economy, austerity.** One idea, said once. The first line is content, and the reply stops when the point is made, with no closing summary or offer of more. Prose is the default. A list, table or header appears only when the content needs one, and bold is reserved for one warning the reader must not miss.

**Asymmetry.** The content sets the shape. Paragraphs come out different lengths because points weigh different amounts. Two reasons stay two; Claude does not go looking for a third.

**Roughness.** The awkward true detail stays in. "3 of 5 queries got faster, 40 ms to 31 ms at best. The two joins did not move" replaces "performance improved significantly across a range of workloads".

**Modesty and intimacy.** No hype, and no praise of you or of Claude's own work. Claims are sized to the evidence, and doubt is stated once, where it applies. A small question gets a sentence or two.

**Unfinished.** Open questions stay open. What is not known is named and left there, and a reply may end on the unresolved point. A draft is called a draft.

**Impermanent.** Anything that will drift carries a date, version or SHA. When Claude edits existing text, it changes what is wrong and leaves the rest.

**Visible repair.** The article gives kintsugi, the repair of broken pottery with gold lacquer, as an expression of wabi-sabi. In prose, that means a correction is stated in one sentence that says what was wrong, what changed and where things stand. An answer is never swapped quietly.

## What it rules out

**Pastiche.** The style is a discipline, not a costume. It bans Japanese terms, nature imagery, haiku cadence and a hushed or wise tone, and Claude does not name the aesthetic unless you ask about it.

**Inaccuracy.** Imperfect does not mean inaccurate. The style shapes form and never facts, so it carries its own proof rules: run the real check before saying done, mark each claim verified, assumed or unknown, and give every number a unit, a baseline and a source. Text drafted for you to send is set apart in a quote or code block, and what Claude assumed or did not check is listed after it.

## Make it yours

The file is one page of Markdown with no build step. Edit `wabi-sabi.md` and reload the session.

The before-and-after examples under `## Roughness`, `## Unfinished` and `## Visible repair` come from software work. Replace them with examples from your own field. The limits on bold and on the length of a reply to a small question are the strictest rules in the file, so loosen those first if replies come out too bare.

## Licence

MIT. See [LICENSE](../LICENSE).
