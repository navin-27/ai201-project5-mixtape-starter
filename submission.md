# AI Usage

I used AI throughout this project to help me understand the existing codebase, explain SQLAlchemy models and relationships, trace the flow of requests from routes to services. It also helped explain Python concepts such as list slicing, conditional logic, and notification handling.

I verified every suggested fix myself by reading the code, reproducing the bugs where possible, running the application, and executing the provided test suite before committing each fix. AI was used as a learning and debugging assistant, while I confirmed the correctness of each fix through testing.

---

# Codebase Map

## Main Files

- **app.py** – Creates the Flask application, configures SQLAlchemy, initializes the database, and registers all route blueprints.
- **models.py** – Defines all SQLAlchemy models including User, Song, Playlist, Rating, ListeningEvent, Notification, Tag, and the association tables used for many-to-many relationships.
- **routes/** – Receives HTTP requests, validates user input, and calls the appropriate service functions. It contains routes for songs, playlists, users, and feeds.
- **services/** – Contains the application's business logic including playlist retrieval, notifications, search functionality, listening streak logic, and activity feed processing.
- **tests/** – Contains unit tests for search, playlists, and listening streak functionality.

## Data Flow Example

When a user rates a song:

POST `/songs/<song_id>/rate`

↓

`routes/songs.py`

↓

`notification_service.rate_song()`

↓

Rating is saved to the database

↓

Notification is created for the original song owner

---

# Root Cause Analysis

## Issue #5 – The Last Song in a Playlist Never Shows Up

### How I Reproduced It

- Started the Flask application.
- Retrieved a playlist using the `/playlists/<playlist_id>/songs` endpoint.
- Observed that the last song in the playlist was missing from the response.

### How I Found the Root Cause

- Traced the request from `routes/playlists.py` to `services/playlist_service.py`.
- Verified that the SQL query correctly retrieved every song in the playlist.
- Found that the function returned `songs[:-1]`, which removes the last element from the list.

### Root Cause

The SQL query correctly returned every song, but Python list slicing with `[:-1]` excluded the final song before the response was returned.

### Fix and Side-Effect Check

Changed:

```python
return [song.to_dict() for song in songs[:-1]]
```

to:

```python
return [song.to_dict() for song in songs]
```

Restarted the application and verified that the playlist endpoint returned every song, including the last one.

---

## Issue #1 – My Listening Streak Keeps Resetting

### How I Reproduced It

- Ran the project test suite.
- The test `test_streak_increments_on_sunday` failed because the streak reset to 1 instead of increasing to 2.

### How I Found the Root Cause

- Traced the execution from `record_listening_event()` to `update_listening_streak()` in `services/streak_service.py`.
- Found that the increment condition excluded Sundays.

### Root Cause

The code only incremented the listening streak when:

```python
days_since_last == 1 and today.weekday() != 6
```

Since `weekday()` returns `6` for Sunday, the increment logic was skipped and the streak reset instead.

### Fix and Side-Effect Check

Removed the unnecessary Sunday condition so that any consecutive calendar day increments the streak.

Verified the fix by rerunning the streak tests and confirming they passed.

---

## Issue #4 – Rating Notification Was Not Created

### How I Reproduced It

- Reviewed the notification workflow.
- Compared the playlist notification process with the song rating process.
- Observed that rating a song successfully saved the rating but never created a notification.

### How I Found the Root Cause

- Traced the request from `routes/songs.py` to `notification_service.rate_song()`.
- Compared it with the working `add_to_playlist()` function.
- Found that `add_to_playlist()` called `create_notification()`, while `rate_song()` never did.

### Root Cause

The `rate_song()` function saved the rating and committed the transaction but never called `create_notification()`. Because of this, the original song owner was never notified when another user rated their song.

### Fix and Side-Effect Check

Added a call to `create_notification()` after saving the rating while ensuring users do not receive notifications for rating their own songs.

Verified that ratings were still saved correctly and notifications were generated for other users.

---

# Git Commit History

Three separate commits were created, one for each bug fix:

- fix: return all songs in playlist
- fix: increment streak on consecutive Sundays
- fix: notify song owner when song is rated

---

# Git Log Screenshot

The project includes one separate commit for each bug fix, as required.

![Git Log](git-log.png)