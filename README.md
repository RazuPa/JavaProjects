# JavaProjects

Interactive browser versions of small Java programs I wrote while learning programming. The demos are built with HTML, CSS and JavaScript and recreate the original programs so you can try them without installing Java. Each demo runs on its own page with no build step and no dependencies.

The original Java sources are not part of this repository.

## Demos

| Demo | Page |
|---|---|
| ATM Simulator | `projects/atm-simulator.html` |
| Calculator | `projects/calculator.html` |
| Dice Game | `projects/dice-game.html` |
| EV Charging Time Calculator | `projects/electric-car-charging-time-calculator.html` |
| Game Score System | `projects/game-score-system.html` |
| Print Table Generator | `projects/print-table-generator.html` |
| Profile Generator | `projects/profile-generator.html` |
| RPG Battle Game | `projects/rpg-battle-game.html` |

## Run locally

Open `index.html` in a browser. Everything is static, so any file server works too:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
index.html      landing page with links to all demos
main.css        shared styles
projects/       one self-contained HTML page per demo
```

## What it practices

Program logic, user input and validation, arrays and loops, and keeping state in a small interactive page.

## License

MIT, see [LICENSE](LICENSE).

## Author

Razmus Pålsson, IT security and software testing student at Dalarna University.
