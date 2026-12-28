# Scout Meal Planner

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **[Visit the project website](https://scoutmealplanner.mirconegri.com)**

A Python console application that generates a randomized multi-day camp menu and a fully scaled shopping list, designed for scout groups cooking over a campfire with no oven or complex equipment.

Replaces a manual spreadsheet process that previously required roughly two hours of planning per trip. Enter headcount and number of days; get a complete plain-text menu and shopping list in seconds.

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Contributing](#contributing)
- [License](#license)

## Preview

**Terminal Interface**

<p align="center"><img src="screenshot/terminal.png" width="650px"></p>

| Shopping List | Menu Overview |
|:---:|:---:|
| <img src="screenshot/shopping_list.png" height="500px"> | <img src="screenshot/menu.png" height="500px"> |

## Features

- Randomized breakfast combinations (bread with Nutella, bread with jam, or tea with bread and jam), each mapped to its own shopping-list entries
- Randomized lunch and dinner combinations built from carbs, protein, and vegetables — plus two distinct fruits per day
- Per-person ingredient quantities (grams/ml) defined once in `meals_data.py` and automatically scaled by participant count
- Generates three output files per run: a human-readable menu, a formatted shopping list, and a CSV for spreadsheet import
- A fresh random menu is produced on every run; individual meals can repeat across days, and the same overall plan can come up again by chance

## Tech Stack

- **Language:** Python 3.10 or later recommended
- **Standard library:** `random`, `collections.defaultdict`, `csv`

`main.py` imports only the Python standard library, and `requirements.txt` lists no third-party packages, so nothing needs to be installed to run the tool.

## Project Structure

```
ScoutMealPlanner/
├── main.py              # Entry point — menu generation and file output
├── meals_data.py        # Ingredient options and per-person quantities
├── requirements.txt     # No third-party packages required
├── .gitignore           # Generated output files
├── screenshot/
│   ├── terminal.png
│   ├── shopping_list.png
│   └── menu.png
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

> Running `main.py` produces `menu.txt`, `shopping_list.txt`, and `shopping_list.csv` in the current working directory. They are covered by `.gitignore` and are not committed to the repository.

## Getting Started

### Prerequisites

- Python 3.10 or later recommended

### Installation

```bash
git clone https://github.com/mirconegri/ScoutMealPlanner.git
cd ScoutMealPlanner
```

No further installation steps are required.

#### Run Online

Run directly in your browser without installing anything:

1. Go to [replit.com](https://replit.com/)
2. Click **Create** → **Import from GitHub**
3. Paste `https://github.com/mirconegri/ScoutMealPlanner`
4. Click **Run**

## Usage

```bash
python3 main.py
```

```
🔥 Welcome to Scout Meal Planner 🔥
Enter number of camp days: 3
Enter number of participants: 12

✅ Menu and shopping list generated!
📁 Check 'menu.txt', 'shopping_list.txt', and 'shopping_list.csv'
```

Enter positive whole numbers: the input is not validated, so non-numeric input stops the program with a `ValueError`, and zero or negative values produce empty or nonsensical output.

Output files generated in the current directory:

| File | Description |
|---|---|
| `menu.txt` | Daily menu — breakfast, lunch, dinner, and fruits |
| `shopping_list.txt` | Aggregated ingredient list with total quantities |
| `shopping_list.csv` | Same list formatted for Excel or LibreOffice |

Sample `menu.txt` content (one day of a run; choices are random):

```
🏕️ Scout Camp Menu 🏕️

Day 1:
  🍞 Breakfast: bread with Nutella
  🍽️ Lunch: Pasta with tuna and peppers
  🍽️ Dinner: Rice with sausages and zucchini
  🍎 Fruits: apples, oranges
```

## Configuration and Environment

No environment variables or configuration files are required. All parameters — number of days and participants — are provided interactively at runtime.

To add new meals or adjust quantities, edit `meals_data.py` directly. Each entry defines ingredients and their per-person amounts; the shopping list aggregates these automatically across all days. An ingredient with no entry in `quantities` defaults to 100 g/ml per person. Breakfast is the exception: `main.py` recognizes the three breakfast strings by keyword (`Nutella`, `jam`, `tea`) to build their shopping-list entries, so a new breakfast option also needs a matching branch in `main.py`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

Maintained by **Mirco Negri** — Computer Science @ UniTrento.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
