# Japanese Wiki

An LLM-maintained wiki of spoken, everyday Japanese, built on Andrej Karpathy's "LLM wiki"
pattern. The LLM writes and maintains every page; I bring the moments, phrases, sources and
questions. Kanji, kana and Hepburn romaji for every phrase; what people say, not what
textbooks write. The rules live in [CLAUDE.md](CLAUDE.md) (AGENTS.md is a symlink to it).

To drive it, open an agent in this folder and talk to it. **Wish** is the main operation:
describe a moment where you didn't have the phrase ("wanted to tell the konbini staff I
don't need a bag"), and you get the natural version back, verified and filed by situation.
Type a phrase you heard (「マジで」) to **capture** it, jot wishes in `inbox.md` when away
and say "process inbox" later, and say "practise" (or "practise trains") for a scripted
dialogue that replays your moments. "regenerate review", "lint the wiki" and plain
questions do what they sound like. `bin/jp <word>` is the offline dictionary check.
