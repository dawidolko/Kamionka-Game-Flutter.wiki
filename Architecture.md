# Architecture

| Folder | What it holds |
| --- | --- |
| [`data/`](https://github.com/dawidolko/Kamionka-Game-Flutter/tree/main/data) | Every number of the game as JSON |
| [`packages/kamionka_rules/`](https://github.com/dawidolko/Kamionka-Game-Flutter/tree/main/packages/kamionka_rules) | All rules in pure Dart |
| [`app/`](https://github.com/dawidolko/Kamionka-Game-Flutter/tree/main/app) | Flutter and Flame: map, quarry, panels, sound, texts |
| [`tools/`](https://github.com/dawidolko/Kamionka-Game-Flutter/tree/main/tools) | Scripts that draw the art and compute the sound |

The app knows the rules; the rules know nothing about Flutter, files or the clock.

- **Time is a parameter.** `tick(now)` catches up with everything since the last call, so a closed game and an open one follow the same path.
- **Chance is in the save.** The random generator is seeded and its state is saved. The same save and the same actions give the same result.
- **An action returns an outcome,** either a problem or a list of events. It never throws for something a player can do.
- **Neighbours, seasons and rivals are computed** from their name and the time, so nothing about them is saved.

More in [`docs/architecture.md`](https://github.com/dawidolko/Kamionka-Game-Flutter/blob/main/docs/architecture.md), [`docs/game-design.md`](https://github.com/dawidolko/Kamionka-Game-Flutter/blob/main/docs/game-design.md) and [`docs/economy.md`](https://github.com/dawidolko/Kamionka-Game-Flutter/blob/main/docs/economy.md).
