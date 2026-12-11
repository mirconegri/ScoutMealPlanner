# Contributing to Scout Meal Planner

Corrections and new meal ideas are welcome.

## How to contribute

1. Fork the repository.
2. Create a branch for your change (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what you changed.

For bugs or ideas (for example dietary restriction filters or new meal templates), open an [Issue](https://github.com/mirconegri/ScoutMealPlanner/issues).

## Guidelines

- Keep the tool dependency-free: `main.py` uses only the Python standard library, and new features should stay that way unless there is a strong reason to add a dependency.
- Meal data lives in `meals_data.py`: each entry defines ingredients and their per-person amounts, and the shopping list is aggregated automatically across all days. Add new meals there rather than hard-coding them in `main.py`.
- Check that `python3 main.py` still runs end to end and produces `menu.txt`, `shopping_list.txt`, and `shopping_list.csv` before opening a Pull Request. Do not commit those generated output files.
