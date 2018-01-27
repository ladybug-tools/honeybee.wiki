<sup>In this document Honeybee refers to [Honeybee[+]](https://github.com/ladybug-tools/honeybee) and not the legacy [Honeybee](https://github.com/mostaphaRoudsari/honeybee) project.</sup>

Honeybee generates a `radout.db` file inside result folder for each study that includes input and output data for the study. `radout.db` is a sqlite3 database file (see http://www.sqlite.org) and includes all of the data found in result folder. This file is added to Honeybee to 1. address the limitations of loading the results from text files (see [this](https://github.com/ladybug-tools/honeybee/issues/195)) and 2. address the needs for scalable cloud-based daylight simulations (see [this](https://github.com/ladybug-tools/honeybee-server-daylight/issues/4)).

## List of available tables in radout.db

Here is a list of tables and columns in `radout.db`.

```sql
# sensors and analysis grids.
CREATE TABLE IF NOT EXISTS Sensor (
          id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT UNIQUE,
          loc_x REAL NOT NULL,
          loc_y REAL NOT NULL,
          loc_z REAL NOT NULL,
          dir_x REAL NOT NULL,
          dir_y REAL NOT NULL,
          dir_z REAL NOT NULL
          );

CREATE TABLE IF NOT EXISTS Grid (
          id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE,
          name TEXT
          );

CREATE TABLE IF NOT EXISTS SensorGrid (
          sensor_id INTEGER,
          grid_id INTEGER,
          FOREIGN KEY (sensor_id) REFERENCES Sensor(id),
          FOREIGN KEY (grid_id) REFERENCES Grid(id)
          );

# light sources
CREATE TABLE IF NOT EXISTS Source (
          id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE,
          name TEXT
          );

CREATE TABLE IF NOT EXISTS State (
          id INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE,
          name TEXT
          );

CREATE TABLE IF NOT EXISTS SourceState (
          source_id INTEGER,
          state_id INTEGER,
          FOREIGN KEY (source_id) REFERENCES Source(id),
          FOREIGN KEY (state_id) REFERENCES State(id)
          );

# light sources and analysis grids relationship
CREATE TABLE IF NOT EXISTS SourceGrid (
          source_id INTEGER NOT NULL,
          grid_id INTEGER NOT NULL,
          FOREIGN KEY (source_id) REFERENCES Source(id),
          FOREIGN KEY (grid_id) REFERENCES Grid(id)
          );

# daylight analysis results
CREATE TABLE IF NOT EXISTS Result (
          sensor_id INTEGER NOT NULL,
          source_id INTEGER NOT NULL,
          state_id INTEGER NOT NULL,
          hoy REAL NOT NULL,
          sky INTEGER,
          direct INTEGER,
          sun INTEGER,
          FOREIGN KEY (sensor_id) REFERENCES Sensor(id),
          FOREIGN KEY (source_id) REFERENCES Source(id),
          FOREIGN KEY (state_id) REFERENCES State(id),
          CONSTRAINT result_id PRIMARY KEY (sensor_id, source_id, state_id, hoy)
          );
```