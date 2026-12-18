# Smart Sports Tournament & League Management System

Java AAT · Group 1 · BMSCE CSE · Object-Oriented Programming with Java

A Java desktop application (Swing) connected to MySQL through JDBC. It manages the
tournament lifecycle: **registration → planning → match management → standings & reports**.

---

## 1. What you need

| Software | Version |
|---|---|
| Java JDK | 8 or newer |
| MySQL Server | 8 or newer |
| MySQL JDBC driver | already included: `lib/mysql-connector-j-9.1.0.jar` |

## 2. Set up the database (one time)

Open a terminal in this folder and run:

```
mysql -u root -p < database/schema.sql
```

Optional: load the demo data (the illustrative *BMSCE Basketball Championship* with
8 teams, 40 players and 8 matches; these are sample figures, not real data):

```
mysql -u root -p < database/sample_data.sql
```

Then open `db.properties` and type your MySQL password after `db.password=`.

## 3. Run the application

- **Windows:** double-click `run.bat`
- **macOS / Linux:** `sh run.sh`

**Login:** username `admin`, password `admin123`

### Running from an IDE (IntelliJ / Eclipse / NetBeans)

1. Open this folder as a project and mark `src` as the source folder.
2. Add `lib/mysql-connector-j-9.1.0.jar` as a library (dependency).
3. Set the working directory to this folder (so `db.properties` is found).
4. Run `app.Main`.

---

## 4. Modules (Slide 9: system architecture)

| Module | Screen (tab) | Main classes |
|---|---|---|
| User management | Login, Users | `LoginFrame`, `UserPanel`, `UserDAO`, `Admin` |
| Team and player | Teams, Players | `TeamPanel`, `PlayerPanel`, `TeamDAO`, `PlayerDAO` |
| Tournament | Tournaments | `TournamentPanel`, `TournamentDAO`, `Tournament` |
| Match (fixtures, venues, schedules) | Matches | `MatchPanel`, `MatchService`, `MatchDAO` |
| Result | Results | `ResultPanel`, `ResultService`, `ResultDAO` |
| Standings | Standings | `StandingsPanel`, `StandingsService`, `FileExporter` |
| Dashboard | Dashboard | `DashboardFrame`, `HomePanel` |

**Layered architecture:** GUI (`ui`) → business logic (`service`) → database access
classes (`dao`) → MySQL through JDBC.

```
src/
├── app/        Main.java (starting point)
├── model/      User, Admin, Player, Coach, Team, Tournament, Match, Result, Standing
├── sports/     Sport (abstract), Basketball, Football, Cricket, Scoring, Ranking
├── dao/        Dao<T>, DBConnection, UserDAO, TournamentDAO, TeamDAO, PlayerDAO, MatchDAO, ResultDAO
├── service/    MatchService, ResultService, StandingsService
├── ui/         LoginFrame, DashboardFrame, BasePanel and one panel per module
├── util/       Validator, FileExporter
└── exception/  InvalidDataException
```

## 5. Where each Java concept is used (Slide 8, for the viva)

| Concept | Where to show it |
|---|---|
| **Encapsulation** | All `model` classes: private fields with getters and setters |
| **Inheritance** | `User` → `Admin`, `Player`, `Coach`; `Sport` → `Basketball`, `Football`, `Cricket`; `BasePanel` → every screen |
| **Abstraction** | Abstract classes `User` (`getRole()`), `Sport` (`getScoreUnit()`, `isDrawAllowed()`), `BasePanel` (`refreshData()`) |
| **Polymorphism** | Each sport overrides its scoring: Basketball win 2 / loss 1 / no draws, Football 3/1/0, Cricket 2/1/0. `Sport.calculatePoints()` and `validateScore()` behave differently for each sport |
| **Interfaces** | `Scoring` (points for win/draw/loss), `Ranking` (implemented by `StandingsService`), `Dao<T>` (CRUD) |
| **Collections** | `List`/`ArrayList` everywhere; `Map`/`LinkedHashMap` in `StandingsService` |
| **Generics** | `Dao<T>` interface; `selectItem(JComboBox<T>, Predicate<T>)` in `BasePanel` |
| **Exception handling** | Custom `InvalidDataException`; `SQLException` and duplicate-entry handling in `BasePanel.handleError()`; try-with-resources in every DAO |
| **File handling** | `DBConnection` reads `db.properties`; `FileExporter` writes the standings report (CSV) |
| **JDBC / CRUD** | Every DAO has add (Create), getAll (Read), update (Update) and delete (Delete) using `PreparedStatement`. Deletes run inside a transaction (`DBConnection.deleteInTransaction`) |
| **GUI** | Swing forms, combo boxes, tables, tabs and dialogs |

## 6. Answers to the likely questions (from the PDF)

- **Two matches at the same time in the same venue?** `MatchDAO.hasVenueClash()` checks
  the same venue and date with an overlapping time (`newStart < existingEnd AND newEnd > existingStart`)
  before a fixture is saved. The match is rejected with a "Venue clash" message.
- **How does the leaderboard update automatically?** Standings are not stored. `StandingsService`
  recalculates them from the recorded results every time, using the sport's scoring rules.
- **Wrong score entered?** Select the match in the Results tab, type the correct score and press
  *Save Result*. The result is updated, and the standings recalculate from the corrected result.
- **Different sports?** The abstract `Sport` class and the `Scoring` interface, with one
  subclass per sport (Basketball, Football, Cricket).
- **Duplicate registrations?** The database has unique keys: tournament name, team name
  within a tournament, and player USN. The app shows a "duplicate entry" message.

## 7. Demo flow (from the PDF)

1. **Team registration:** Tournaments tab → create *BMSCE Basketball Championship*. Teams
   tab → register teams. Players tab → register players.
2. **Fixture generation:** Matches tab → schedule a match with date, time and venue. Try
   the same venue at an overlapping time to show the clash check.
3. **Score entry:** Results tab → choose the match and enter the scores.
4. **Result validation:** enter a draw in basketball (rejected) or a negative score (rejected).
5. **Leaderboard:** Standings tab → see the recalculated table → *Export Report*.

