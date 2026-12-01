# Livestock Birth & Release Monitoring System

A Java console application for recording livestock births and tracking when animals are released. Built as a team project for **OOP 101** at **Batangas State University – Alangilan Campus** (Section IT-2105, Team 12, AY 2026–2027).

## Features

- **Add Animal** – record an animal's ID, type, breed, birth date, tag number, and farm section
- **Record Release** – mark an animal as released, with a release location and a Y/N confirmation step
- **View All** – display every record in a formatted table
- **Search by ID** – look up one animal, including its age and release location (case-insensitive)
- **Summary Stats** – total, active, and released counts
- **Input validation** – rejects empty fields, duplicate IDs, and badly formatted dates

## OOP Concepts Demonstrated

| Concept | Where |
|---|---|
| **Abstraction** | `Animal` is an abstract base class with the abstract method `displayDetails()` |
| **Encapsulation** | Private fields with getters/setters in `Animal`, `Livestock`, and `FarmOwner` |
| **Inheritance** | `Livestock extends Animal` |
| **Polymorphism** | `Livestock` overrides `displayDetails()`; `AnimalManager` calls it on `Animal` references |
| **Exception handling** | `IllegalArgumentException`, `DateTimeParseException`, and custom error messages in `Main` |
| **Collections** | `ArrayList<Animal>` managed by `AnimalManager` |

## Project Structure

```
├── Animal.java         # Abstract base class (id, type, breed, birth date, status, release location)
├── Livestock.java      # Concrete subclass adding tag number and farm section
├── AnimalManager.java  # Manages the ArrayList of animals: add, search, release, display, stats
├── FarmOwner.java      # Farm owner model (owner info and list of owned farms)
└── Main.java           # Console menu and program entry point
```

## Requirements

- Java Development Kit (JDK) 8 or higher (uses `java.time`)

## How to Run

```bash
# Compile all source files
javac *.java

# Run the program
java Main
```

## Usage

```
=== LIVESTOCK BIRTH & RELEASE MONITORING SYSTEM ===

--- MAIN MENU ---
[1] Add Animal
[2] Record Release
[3] View All
[4] Search ID
[5] Summary Stats
[6] Exit
Choice:
```

### Adding an animal

| Prompt | Required | Example |
|---|---|---|
| ID | Yes (must be unique) | `ANI-001` |
| Type | Yes | `Cow` |
| Breed | Yes | `Brahman` |
| Birth Date | Yes (`YYYY-MM-DD`) | `2026-03-15` |
| Tag Number | No (defaults to `N/A`) | `T-045` |
| Farm Section | No (defaults to `General`) | `North Pasture` |

### Recording a release

Enter the animal's ID, a release location (defaults to `Main Field` if left blank), then confirm with `Y`. An animal that is already released cannot be released again.

### Sample output (View All)

```
---------------------------------------------------------------------------------------
ID       TYPE       BREED              BIRTH DATE   STATUS     TAG NO.    SECTION
---------------------------------------------------------------------------------------
ANI-001  Cow        Brahman            2026-03-15   Active     T-045      North Pasture
---------------------------------------------------------------------------------------
```

## Notes

- Records are stored in memory only, so data is cleared when the program exits.
- `FarmOwner` is defined but not yet connected to the main menu.

## Team

**Team 12 – IT-2105**, Batangas State University, Alangilan Campus

- Abarquez, Clark John D.
- Rosete, Dustin Ahron T.
- Sena, Hendrix D.

## License

This project was created for academic purposes.
