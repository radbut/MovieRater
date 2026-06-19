# MovieRater

A Java + SQLite (JDBC) command-line application that normalises the
`movie_habits.csv` dataset into three related tables (`User`, `Movie`,
`ViewingHabit`) and offers nine data-management functionalities. Every
aggregate calculation (means, sums, counts) is performed in SQL.

## Step 1 — Get the SQLite JDBC driver (required, one-time)

The app talks to SQLite through the **xerial sqlite-jdbc** driver. It is a
single `.jar` file you place in the `lib/` folder.

1. Open this page: <https://github.com/xerial/sqlite-jdbc/releases>
2. Download the latest `sqlite-jdbc-<version>.jar`
   (e.g. `sqlite-jdbc-3.46.1.3.jar`). Direct alternative: search
   "sqlite-jdbc" on Maven Central (<https://central.sonatype.com/artifact/org.xerial/sqlite-jdbc>)
   and download the `jar`.
3. Move that `.jar` file into the `lib/` folder of this project.

After this, `lib/` should contain one file, e.g. `lib/sqlite-jdbc-3.46.1.3.jar`.

## Step 2 — Compile

Open a terminal in the project root (the folder containing this README) and run:

```bash
javac -cp "lib/*" -d out src/*.java
```

This compiles the sources into an `out/` folder.

## Step 3 — Run

```bash
java -cp "out:lib/*" Main
```

(On Windows the classpath separator is `;` instead of `:` →
`java -cp "out;lib/*" Main`.)

On first launch the program finds `movierater.db`. If for any reason the
database is empty, it rebuilds the schema and imports `movie_habits.csv`
automatically, so the app always starts with data.

## Database schema

```
User(UserID PK, Age)                       -- Email TEXT added by option 9
Movie(MovieID PK, Title, ReleaseYear, Director, Genre)
ViewingHabit(ViewingHabitID PK AUTOINCREMENT,
             UserID  -> User.UserID,
             MovieID -> Movie.MovieID,
             MinutesWatched)
```
