# By The Order Of The Jarl

A Skyrim Special Edition mod that turns completed bandit bounties into public
justice. Heads you bring back for the Jarl don't just vanish into a reward
dialogue. They end up on display outside the city, under the Jarl's proclamation.

Built as an add-on for JaySerpa's **Headhunter – Bounties Redone**.

## Concept

When you hand in a bandit bounty head through Headhunter, the Hold registers it.
Nothing happens at once. By the next morning, workers have raised pikes
outside the city, the Jarl's notice is posted, and the head is on display. Each
further bounty adds another head to the installation.

The mod reuses the vanilla world and Headhunter's own bounty flow. It does not
replace or change how bounties are given, completed or rewarded.

## Features

- Hooks into Headhunter's dead-target turn-in, for player-delivered heads only.
- Per-Hold tracking of pending and displayed heads (Whiterun, Haafingar,
  Eastmarch, the Rift, the Reach).
- Heads are put on display at 06:00 the following in-game morning.
- Whiterun: building materials are replaced by a finished installation with
  three pikes, a readable Jarl's notice, a proclamation board and props.
- Lightweight: preplaced references, no spawning, no periodic polling.

## Status

**Early prototype. Not ready for general use.**

- Whiterun is the only Hold with a display. The other Holds track counts but show nothing yet.
- The bounty-to-display loop has not yet been confirmed end to end in game.
- Some display assets are still being finalized.
- Save compatibility between prototype versions is not guaranteed. Use a new game.

## Requirements

- Skyrim Special Edition / Anniversary Edition (masters: Skyrim.esm,
  Update.esm, HearthFires.esm, Dragonborn.esm)
- Headhunter – Bounties Redone by JaySerpa (master:
  `Headhunter - Bounties Redone.esp`)

No SKSE requirement at present.

## Installation

Install with a mod manager (MO2 recommended) and enable
`ByTheOrderOfTheJarl.esp` after Headhunter. The mod's loose
`Scripts\HelloJarl_TargetIsDead.pex` must override Headhunter's copy, so give
this mod higher priority than Headhunter.

### Building from source

Papyrus sources are in `Source/Scripts`. They compile with
[pyro](https://github.com/fireundubh/pyro) using `skyrimse.ppj`. Adjust the
absolute paths in it to your setup. The CK-generated quest-fragment script should
be recompiled through the Creation Kit.

## Credits

- **JaySerpa**: Headhunter – Bounties Redone, the bounty system this mod extends.
  Head meshes are used from Headhunter and are not redistributed.
- **Oaristys**: base resources for the notice and proclamation board meshes and
  textures. *(Source and permissions to be confirmed before release.)*
- Bethesda Game Studios: Skyrim and the Creation Kit.
