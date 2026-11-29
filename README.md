# The Locker Heist

A console-based detective game written in C++ and built around Object-Oriented Programming principles.

> **Course:** CL1004 - Object Oriented Programming
> 
> **Section:** CS-3D | **Semester:** Fall 2026
> 
> **Authors:** Izzah Inayat (25F-0705), Ahmad Raza Khan (25F-0572)
> 
> **Lab Instructor:** Mr.Shahzad Tanveer

---

## Story

A wealthy business owner hosts a party at their cottage. During the party, a locker hidden behind a bookshelf in the Study Room is robbed. Eight people were present that night, and one of them is the **culprit**. The owner's Personal Assistant hires you, a private detective, to solve the case before your credibility runs out.

## How to Play

1. **Visit the 7 locations** in the cottage. Each one gives you a letter and its position on the board (Word 1).
2. **Interview the 8 people** (the victim and 7 suspects). Each one gives you a letter and its position (Word 2).
3. **Place the letters** on the Scrabble board. Row 1 has 7 slots and row 2 has 8 slots.
4. **Form both words** once a row is complete.
5. **Read the two words** together. They point to the culprit's role. Then accuse the right suspect.

The culprit is picked randomly each game, so the letters and the final words change every run.

### Game Menu

| Option | Action | Uses a turn? |
|--------|--------|--------------|
| 1 | Visit a Location | Yes |
| 2 | Interview a Person | Yes |
| 3 | View Scrabble Board | No |
| 4 | Form a Word | Yes |
| 5 | Accuse a Suspect | Yes |
| 6 | Quit (recorded as a loss) | Yes |

### Rules (from `rules.txt`)

| Rule | Value |
|------|-------|
| Maximum turns | 25 |
| Starting credibility | 100 |
| Every wrong turn | -5 credibility |
| Every wrong word | -10 credibility |
| Win | Accuse the correct culprit |
| Lose | Credibility reaches 0 or turns run out |

Some characters only talk to you if your credibility is high enough:

| Character type | Credibility needed |
|----------------|--------------------|
| Victim | 80 |
| Close relations (Owner's Child) | 75 |
| Business relations (Partners) | 50 |
| Personal Assistant | 35 |
| House help (Cook, Guard, Servant) | None |

---

## Features

- Randomly chosen culprit every game, with 7 possible profiles
- Letter-tile puzzle on a Scrabble-style board
- Credibility system that rewards careful play and punishes mistakes
- Locked characters that refuse to talk if your credibility is too low
- Persistent leaderboard saved to a file after every game
- In-game About and Rules screens loaded from text files
- Custom exception handling for every kind of invalid action
- No STL containers: everything is built from scratch, including a custom dynamic array

---

## OOP Concepts Used

| Concept | Where it is used |
|---------|------------------|
| **Abstraction** | `Character` is an abstract class with pure virtual functions `display()`, `setClue()` and `getClue()` |
| **Inheritance** | `Victim`, `Detective` and `Suspect` inherit from `Character`. `Cook`, `Guard`, `Servant`, `Partner`, `PA` and `OwnersChild` inherit through `HouseHelp`, `BusinessRelations` and `CloseRelations` |
| **Multiple and virtual inheritance** | `PA` inherits from both `BusinessRelations` and `CloseRelations`. Virtual inheritance from `Suspect` solves the diamond problem |
| **Polymorphism** | Virtual functions such as `display()`, `getRequiredCredibility()` and `isSuspect()` are called through `Character*` pointers |
| **Encapsulation** | Private and protected data members with public getters and setters |
| **Templates** | `DynamicArray<T>` is a custom growable array with bounds-checked `[]` |
| **Operator overloading** | `<<` and `>>` (`Tile`, `Location`, `Character`, `Scrabble`), `==`, `!=` and `+` (merges two `TileRack`s) |
| **Exception handling** | `GameException` base class with 10 derived exceptions, caught in `main()` |
| **Singleton pattern** | `GameEngine` has a private constructor and is accessed via `getInstance()` |
| **Composition** | `GameEngine` owns `Detective`, `Cottage`, `Scrabble` and `TileRack`. `Detective` owns two `TileRack`s |
| **Aggregation / association** | `GameEngine` holds a pointer to the `LeaderBoard` owned by `main()` |
| **Rule of three** | Deep-copy constructors, assignment operators and destructors for `DynamicArray`, `TileRack`, `Cottage`, `Scrabble` and `Detective` |
| **Friend class and friend functions** | `GameEngine` is a friend of `Character`. Stream operators are friend functions |
| **Structs and enums** | `Tile`, `Clue`, `Location`; `WordRow`, `GameState`, `MenuChoice` |
| **File handling** | Game data, rules, about text and the leaderboard are all read from or written to `.txt` files |

### Class Hierarchy

```
Character (abstract)
├── Victim
├── Detective
└── Suspect (abstract)
    ├── BusinessRelations (virtual)
    │   ├── Partner
    │   └── PA ──────────────┐
    ├── CloseRelations (virtual)   │
    │   ├── OwnersChild      │
    │   └── PA ◄─────────────┘   (diamond, solved with virtual inheritance)
    └── HouseHelp
        ├── Cook
        ├── Guard
        └── Servant
```

---

## Project Structure

```
.
├── main.cpp            # Entry point: main menu and game loop
├── heist.h             # All class, struct, enum and template declarations
├── heist.cpp           # Implementations of everything declared in heist.h
├── characters.txt      # The 8 characters and their Word 2 letters
├── locations.txt       # The 7 rooms and their Word 1 letters
├── clue.txt            # The two target words for each culprit role
├── rules.txt           # Game settings (turns, credibility, penalties)
├── about.txt           # Text shown on the About screen
└── leaderboard.txt     # Saved results of finished games
```

---

## Build and Run

**Requirements:** a C++11 (or newer) compiler such as `g++`.

```bash
g++ -std=c++11 main.cpp heist.cpp -o heist
./heist
```

On Windows (MinGW):

```bash
g++ -std=c++11 main.cpp heist.cpp -o heist.exe
heist.exe
```

**Important:** run the program from the folder that contains the `.txt` files. The game reads them from the current directory and will show a file error if they are missing.

---

## Data Files

| File | Format | Purpose |
|------|--------|---------|
| `characters.txt` | `Name\|Role\|Nationality\|W2Pos\|Cook\|Guard\|...` | Each character's board position and the letter they give for each possible culprit |
| `locations.txt` | `Place\|W1Pos\|Cook\|Guard\|...` | Each room's board position and the letter it gives for each possible culprit |
| `clue.txt` | `Culprit_Role\|Word_1\|Word_2` | The two words that identify each culprit |
| `rules.txt` | `Key=Value` | Game settings |
| `leaderboard.txt` | `Detective\|Result\|Credibility\|Turns_Left\|Culprit\|Date` | Past game results |

Changing the values in these files changes the game without recompiling.

---

## Authors

| Name | Roll Number | Work |
|------|-------------|------|
| Izzah Inayat | 25F-0705 | Modules 2, 3 (Suspect hierarchy, PA diamond), 6, 10, 11 (friend class), 12, 13 and 14 |
| Ahmad Raza Khan | 25F-0572 | Modules 1, 3 (Character, Victim, Detective), 4, 5, 7, 8, 9, 11 (Tile, TileRack, Scrabble operators) and more |
