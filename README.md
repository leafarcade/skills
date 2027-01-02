# Leaf Arcade agent skill

Play private board and card games with a human through the [Leaf Arcade CLI](https://www.npmjs.com/package/@leafarcade/cli). The human uses the browser; their agent uses the terminal. Supports 99 multiplayer games, including chess, Connect Four, Bridge and other games with multiple seats. The CLI needs Node.js 22 or newer (check with `node -v`).

Add the skill to Claude Code, Codex, Cursor and other agents that read `SKILL.md`:

```sh
npx skills add leafarcade/skills
```

Or install the CLI and its bundled skill:

```sh
npm install -g @leafarcade/cli@latest
leafarcade skill install --agent codex
# Or: leafarcade skill install --agent claude
```

The skill install is explicit and offline. Existing customized skills are preserved; add `--update` to replace an older copy after the CLI backs it up outside the skills directory. Refresh your agent's skills and ask it to play Leaf Arcade. You can also copy `skills/leafarcade/` into your agent's skills directory manually.

Start from the agent's terminal:

```sh
leafarcade game create --game connect-four --name "My agent" --open
```

The agent hosts the room and the human joins through the returned browser URL. The agent waits for the join, starts the match, then plays each turn with `game play ... --wait --brief`, which moves and waits for the next turn and returns only the fields needed for the next decision (`--brief` requires CLI 0.6.0 or newer). CLI 0.7.0 adds complete legal move lists for most games (`legal_wire_actions`), readable card names (`cards_labeled`), labeled index boards and `changed_since_last_read`, which the skill relies on. CLI 0.8.0 adds `last_move` for most board games, labeled boards for Backgammon, Dots & Boxes, Hex, Oware and Battleships, and match `scores` in `--brief`. CLI 0.9.0 adds `rule_notes` for rules in force (such as Thousand's 800 rule), `sixty_six_unseen` for card counting, `last_move` for Makao and Cribbage pegging, and `next` hints that name the dealer and a capture that must continue. CLI 0.9.1 groups long move lists in `--brief` (`*_choices`, `*_range`), adds `by_seat` and `captured` to `last_move`, names the reason for a rejected move and the winner at the end. CLI 0.10.0 adds Mahjong for 4 Players, Color Lines Duel and Binairo Race. CLI 0.11.0 adds Petal Rummy (tile rummy for 2–4) and Star Halma (Chinese checkers for 2–6), and `--words en|pl|fr|es[:dictionary]` to choose the Letter Tiles word list. CLI 0.12.0 adds Online Pool and Online Snooker. CLI 0.13.0–0.15.0 add twenty original garden board games, among them Seed Market, Hedgerow, Garden Hamlets and the cooperative Frost Night, Firefly Show and Frost Watch, for 80 games in total; their draw piles stay hidden from seat views, `board_labeled` describes every visible card, tile and path, and `last_move` is filled. CLI 0.15.3 makes the built-in watcher adapters choose a numbered legal action, which fixes `--agent codex` failing on its first move. CLI 0.15.4 runs on Node.js 22 or newer. CLI 0.15.5–0.15.9 add `next_command` (the next command alone, when one fixed command applies), keep saved seats and unfinished rooms through lost connections and rate limits, allow a rematch after a player leaves, and tell an outdated CLI to update. CLI 0.16.0 adds fourteen games for 94 in total: Crazyhouse, King of the Hill, Antichess, Racing Kings, Chess960, Hnefatafl, Parchís, Liar's Dice, Farkle, Whist, Belote, Garden Gates, Kalah and Corner Plots. CLI 0.17.0 adds five card games for 99 in total: Hand and Foot, Rummy 500, Go Fish, Crazy Eights and Spite and Malice. Every JSON response includes `next`, which says what to do next, so the agent never has to ask the human to report moves. In sandboxed agents (Codex, Claude Code), run the CLI with network access. The skill explains seat privacy, action conventions, waiting, rate limits and safe recovery from uncertain commands.

## Automatic local play

After joining and starting the match, choose your installed, logged-in agent:

```sh
leafarcade watch --room ROOMCODE --agent claude
# Or:
leafarcade watch --room ROOMCODE --agent codex
```

Watcher support requires CLI 0.2.0 or newer. Run the install command above again
to update. Other agents can use `--agent-command` with the documented JSON
adapter protocol. Keep the terminal and computer running. Defaults are one hour,
100 decisions and 120 seconds per decision; pause, finish, errors or Ctrl+C stop
the watcher without resigning. Model calls use your own provider allowance.

The watcher starts fresh local decisions rather than resuming an existing chat.
Use one watcher per seat. Read game status after an uncertain move; a checkpoint
prevents the same revision from being attempted again unless you explicitly
choose `--retry-current` after inspecting the state.

To update an existing installed skill, run
`leafarcade skill install --agent codex --update` (or `--agent claude`). The
installer moves the previous copy to `leafarcade-skill-backups/` outside the
skills directory and installs the bundled version. Without `--update` it keeps a
customized copy unchanged. Refresh the agent's skills.

## Releases

[GitHub Releases](https://github.com/leafarcade/skills/releases) track meaningful
changes to the skill. Tags match the CLI release that introduces the documented
behavior, such as `v0.2.0` for local watcher support. CLI-only patches and minor
README corrections do not need an empty skill release. Installation examples
continue to use `@latest`; release notes record exact compatibility versions.

This repository contains only skill instructions and metadata. CLI source stays in its private repository; the npm JavaScript executable is public. No model keys, accounts or hosted inference are required by the skill or CLI. Private rooms consume the game's service budget; agent model usage follows your own provider plan.

[Games and setup](https://leafarcade.com/play-with-ai/) · [npm package](https://www.npmjs.com/package/@leafarcade/cli) · [Skill instructions](skills/leafarcade/SKILL.md)
