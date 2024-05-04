This article describes the data that the LIFE4 app has to work with, how it gets it, where it's stored, etc.

## Data Types
**Songs/Charts** describe the different songs and their associated charts within DDR itself.
- Song information contains the song's title, artist, original mix, and contain a collection of Charts (one-to-many).
- Chart information contains the chart's style, difficulty class, and difficulty number, and is associated with a Song.
- This information is provided by the `songs.csv` data file and can be updated remotely (see [Data Updates and Versioning](#data-updates-and-versioning)).
- Songs and Charts use database tables `SongInfo` and `ChartInfo`, and expose the DB view `DetailedChartInfo` which bundles the associated Song information with one of its specific Charts.

**Chart Results** describe the scores that a particular user has on a particular Chart.  They can be thought of as a user's "high scores".
- Chart Results contain the score, EX score (if available), and clear type for that run of the chart, as well as data to match the chart to a specific chart.
- EX scores are **optional**, and cannot be provided by an external score source.  These are typically provided by Trials since EX score is a primary scoring metric for most ranks and is always collected in that flow.
- Chart Results are provided by external score providers like DDR Score Manager and Sanbai Icecream, as well as by entering LIFE4 Trials.
- Chart Results use the database table `ChartResult`.

**Ranks** describe the goals for every rank in the LIFE4 system.
- Rank information contains a list of goals that are identified by IDs, and lists of supported game versions that map to the goal sets that game is asking for.
- The information describing a single Rank's requirements includes the play style the goal applies to (currently always SINGLE), the number of items the user needs to get (if not all of them), a goals list the user can pick and choose from, and a mandatory goals list that must all be completed.
- This information is provided by the `ranks.json` data file and can be updated remotely (see [Data Updates and Versioning](#data-updates-and-versioning)).
- Rank definitions don't use the database.

**Goal States** describe the state of a particular goal within the LIFE4 ranking system (such as "Score 900,000 on a L14").
- This state reflects the current _hard_ state of a goal (incomplete, complete, or hidden).  It does NOT know anything about the specific progress of a goal; these are calculated at runtime with the user's most up-to-date information.
- Goal States are updated when the user makes a deliberate change in their goal states in-app.
- Goal States use the database table `GoalState`.

**Trials** describe the available Trials that a user can participate in.
- Trial information contains the name and difficulty of the Trial, the songs that make up the Trial, and the goals required for each of the different ranks the Trial supports.
- **Placements** use the same structure as Trials, but lack goal breakdowns and instead contain the class the user would start at given an adequate performance.
- **Events** contain rank bracket information instead of goal breakdowns for individual ranks.
- This information is provided by the `trials.json` and `placements.json` data files, and `trials.json` can be updated remotely (see [Data Updates and Versioning](#data-updates-and-versioning)).
- Trial definitions don't use the database.

**Trial Results** describe the scores that a particular user got across a specific LIFE4 Trial run.
- Trial Session information contains the Trial that was undertaken, the date/time of the attempt, the goal that was shooting for, and whether the goal was achieved.
- Trial Song information contains the position in the song list the entry is for, the score and EX score, a `passed` flag, and optionally, counts of the different judgments the user got on that play.
- Judgment breakdowns are only present for Trials with a goal that have a maximum number of bad judgments.
- Trial Results use the database tables `TrialSession` and `TrialSong`, with a helper view `TrialSessionEXScore` that sums the EX scores across each Trial run.

**Ignore Lists** describe sets of songs that are present in the game for some players, but are not accessible for all.
- This could be for a number of reasons like being unlockable EXTRA SAVIOR songs, songs restricted to gold cabs, and songs that require a separate paid GRAND PRIX content.
- Ignore list data contains two key items: `group`s of songs, and `list`s of groups that apply to a particular game setup.
  - `group`s contain information about an unlock group, how they're unlocked (if at all), and the songs that it contains.
  - `list`s generally correspond to a machine's setup and are selectable by the player, such as "Gold Cab A3" or "US White Cab A20".
  - `list`s contain information about the setup to identify it, the game version it's based on, a `groups` list of unlockable items, and a `locked_groups` list of completely ignored items.
- This information is provided by the `ignore_lists.json` data file and can be updated remotely (see [Data Updates and Versioning](#data-updates-and-versioning)).
- The selected ignore list is stored by ID in Settings.  It does not use the database.

**Partial Difficulties** TODO

**MOTD** TODO

## Data Updates and Versioning

The LIFE4 app is set up with a versioning and remote updating system that ensures that users will always have the freshest data, even without an app update.  This approach is broken into three phases:
- First, the data bundled with the app is loaded.
- Second, the app checks for the presence of a cached version of the same data.
  - If no cached data exists, continue.
  - If cached data exists, but the version is behind the bundled version, the cached data is discarded.
  - Otherwise, the cached data becomes the primary data.
- Third, the app requests the remote version of the same data.
  - If the remote data is a higher version than the primary data, the remote data is cached to be read later and becomes the primary data.

Each data file has up to two version numbers: `version` and `major_version`.
- An updated `version` number indicates the data is newer and should be used.
- An updated `major_version` number indicates that the new data is incompatible with the current app version and should be updated.
  - This condition shows the user a dialog indicating there's a new app version available and that they should upgrade.