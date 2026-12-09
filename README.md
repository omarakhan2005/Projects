# Projects

A collection of beginner Python projects.

## Projects

### Battleship

A simple command-line Battleship guessing game. The program generates a hidden ship location on a 5 × 5 board and gives the player four turns to find it.

**Features:**
- Random ship placement
- Input validation
- Board updates after missed guesses
- Quits early when `-1` is entered

**Run:**

```bash
python Battleship
```

### Budget Tracker

A command-line monthly budget manager that tracks expenses, summarizes spending by category, and saves data between sessions.

**Features:**
- Set a monthly budget
- Add, view, and delete expenses
- Calculate total and remaining amounts
- View spending totals by category
- Detect when spending exceeds or reaches the budget
- Save and load data in `budget_data.txt`

**Run:**

```bash
python "Budget Tracker"
```

### DNA Profile Matcher

A command-line program that compares DNA sequences from suspect files against a small sample profile. It divides each sequence into three-character codons, counts codons that appear in the sample, and reports whether the profile reaches the match threshold of three codons.

**Features:**
- Reads DNA sequences from text files
- Splits sequences into codons
- Counts matches against the sample codons `GTA`, `GGG`, and `CAC`
- Reports whether the suspect's profile matches the threshold for further investigation

The program currently checks `suspect1.txt`, `suspect2.txt`, and `suspect3.txt`.

## Requirements

- Python 3

## Getting Started

Clone the repository and run a project from the repository root:

```bash
git clone https://github.com/omarakhan2005/Projects.git
cd Projects
python Battleship
```

Or replace `Battleship` with `"Budget Tracker"` to run the budget tracker.
