# Habit Duel Tracker (Click)

A console-based habit and mood tracker built around a friendly mascot named **Click** (also referred to as **Clicky**). Instead of comparing yourself with other people, Click helps you focus on your own daily progress by comparing today's results with yesterday's.

## Problem and Solution

Why do we often compare ourselves to other people instead of looking at our own progress? In everyday life, it is easy to watch what others achieve, how fast they move, and how consistent they seem, and then feel like our own small steps do not matter enough. This habit affects almost everyone trying to build something new: comparison creates pressure, lowers motivation, and makes it much easier to give up on daily routines.

To break this cycle of constant comparison, we need a way to shift the focus back to our own personal growth. That is why I created a console habit tracker built around a friendly mascot named Clicky. Instead of competing with other people, Clicky follows one simple rule: compare yourself only with who you were yesterday. In daily use, Clicky works like a short, supportive check-in right inside the console:

- **Mood & day check-in:** Clicky asks how you are feeling and how your day went, and saves your response so you can see how your mood connects to your habits.
- **Simple +/- tracking:** Next, Clicky invites you to mark your habits for today using `+` (done) or `-` (missed) and records your daily score.
- **Today vs. yesterday comparison:** At any moment, you can compare today's progress directly with your own results from yesterday — keeping the focus purely on your personal growth rather than anyone else's.

## User Flow

When the program starts, Click guides the user through a clear step-by-step console flow:

1. **Daily mood & Note check-in**  
   First, Click greets the user and asks: *"How was your day? Pick an option:"* with five choices (`1. Great`, `2. Good`, `3. Okay`, `4. Tired`, `5. Bad`). Next, Click asks if the user wants to share any thoughts or worries (`Note:`), allowing them either to type a short note or press `Enter` to skip. The mood and note are saved for the current day.

2. **Quick habit marking (`+/-`)**  
   Right after the check-in, Click displays the user's current habits and asks what was done today. The user can mark multiple habits in one line using `+` or `-` (for example, `1 - 2 - 3 +` or `1+`), or press `Enter` to skip. Click updates the statuses and streaks accordingly.

3. **Dashboard & "Today vs. Yesterday" duel**  
   Click prints a summary dashboard showing today's score against yesterday's (`Today: 1/3 | Yesterday: 3`), the duel status (`BEHIND YESTERDAY` or ahead), a visual progress bar (`[###.......] 33%`), current mood, total wins, streak, and a tip on how many habits are needed to beat yesterday.

4. **Main action menu (`0-6`)**  
   Below the habit list, Click opens an interactive menu where the user chooses what to do next:
   - `1. Add` — add a new habit to the list.
   - `2. Mark(+/-)` — update habit statuses if something was completed later or marked by mistake.
   - `3. Delete` — remove a habit from the list.
   - `4. New day` — save today's score as yesterday's benchmark, reset daily checkmarks, and move to the next day.
   - `5. Weekly mood` — view mood statistics and history over the week.
   - `6. Day #1 reset` — reset all progress back to Day #1 for a fresh start.
   - `0. Exit` — save data and close the program.

5. **Input Validation & Error Handling**  
   If the user enters an invalid option (such as a mood outside `1-5`, a menu number outside `0-6`, or a habit number greater than the total number of habits), Click does not crash — it displays an error message and prompts the user to try again.

## Console Example

```text
Click: How was your day? Pick an option:
  1. Great
  2. Good
  3. Okay
  4. Tired
  5. Bad
Choose 1-5: 1
Click: Want to share any thoughts or worries? (type or Enter to skip)
Note:
Click: Saved "Great" for Day #2.

Click: What did you do today? Mark with + or -::
  1. [ ] running (streak: 1)
  2. [ ] Read 10 pages of a book (streak: 1)
  3. [ ] 10-minute walk outside (streak: 1)
Enter e.g. '1 + 2 -', '1+', or Enter to skip: 1 - 2 - 3 +
Click: Updated 1 habit(s).

Click: Have a great day! See you in the next day!

================================================================
Today: 1/3 | Yesterday: 3 | Duel: BEHIND YESTERDAY (-2)
Bar: [###.......] 33% | Mood: Great | Wins: 1 | Streak: 2
Tip: Yesterday: 3. Do 3 more to beat yesterday!

Your habits:
  1. [ ] running (streak: 1)
  2. [ ] Read 10 pages of a book (streak: 1)
  3. [+] 10-minute walk outside (streak: 2)
```

## Code Breakdown

### Part 1 — Data Persistence (`habit_mood_data.json`)
Sets up constants (`DATA_FILE`, `MASCOT`, `MOODS`) and saves/loads progress in `habit_mood_data.json`. `load_data()` returns a safe empty dictionary if the file is missing or corrupted, and `save_data()` writes formatted JSON (`ensure_ascii=False`) while catching write errors.

```python
"""Habit Duel Tracker (Console) with mascot Click, +/- marks, mood log & yesterday duel."""
import json
from pathlib import Path

DATA_FILE = Path(__file__).resolve().parent / "habit_mood_data.json"
MASCOT = "Click"
MOODS = ("Great", "Good", "Okay", "Tired", "Bad")


def load_data(path=DATA_FILE):
    empty = {"habits": [], "yesterday_done": 0, "duel_wins": 0, "mood_logs": []}
    if not path.exists():
        return empty
    try:
        raw = json.loads(path.read_text(encoding="utf-8"))
        if not isinstance(raw, dict):
            return empty
        return {
            "habits": raw.get("habits", []) if isinstance(raw.get("habits"), list) else [],
            "yesterday_done": int(raw.get("yesterday_done", 0)) if isinstance(raw.get("yesterday_done"), int) else 0,
            "duel_wins": int(raw.get("duel_wins", 0)) if isinstance(raw.get("duel_wins"), int) else 0,
            "mood_logs": raw.get("mood_logs", []) if isinstance(raw.get("mood_logs"), list) else [],
        }
    except (OSError, json.JSONDecodeError, ValueError):
        return empty


def save_data(data, path=DATA_FILE):
    try:
        path.write_text(json.dumps(data, indent=2, ensure_ascii=False), encoding="utf-8")
    except OSError:
        pass
```

### Part 2 — Stats, Duel Evaluation, and Dashboard
Calculates completed habits and streaks, searches habits by name, evaluates the "Today vs. Yesterday" duel, and prints the dashboard. `count_completed()` and `best_streak()` summarize progress, `find_habit_index()` performs a case-insensitive linear search, `evaluate_duel()` and `make_bar()` build status and a text progress bar, and `print_habits()` / `print_status()` display everything in the console.

```python
def count_completed(habits):
    return sum(1 for h in habits if h.get("done_today") is True)


def best_streak(habits):
    return max([h.get("streak", 0) for h in habits if isinstance(h.get("streak"), int)] + [0])


def find_habit_index(habits, name):
    target = name.strip().lower()
    for i, h in enumerate(habits):
        if str(h.get("name", "")).strip().lower() == target:
            return i
    return -1


def evaluate_duel(done_today, total_habits, yesterday_done):
    diff = done_today - yesterday_done
    if total_habits == 0:
        return ("READY", diff, "Add a habit (option 1) to start the duel.")
    if done_today > yesterday_done:
        return ("AHEAD OF YESTERDAY", diff, f"You beat yesterday by +{diff}!")
    if done_today == yesterday_done:
        msg = "1 more habit puts you ahead!" if done_today < total_habits else "All habits done!"
        return ("TIED WITH YESTERDAY", diff, msg)
    need = yesterday_done - done_today + 1
    return ("BEHIND YESTERDAY", diff, f"Yesterday: {yesterday_done}. Do {need} more to beat yesterday!")


def make_bar(done_today, total_habits, width=10):
    if total_habits <= 0:
        return "[" + "." * width + "] 0%"
    pct = int((done_today / total_habits) * 100)
    filled = max(1, int((done_today / total_habits) * width)) if done_today > 0 else 0
    return "[" + "#" * filled + "." * (width - filled) + f"] {pct}%"


def print_habits(habits, title="Your habits"):
    print(f"\n{title}:")
    if not habits:
        print("  (No habits yet - choose 1 to add one)")
        return
    for i, h in enumerate(habits, 1):
        mark = "[+]" if h.get("done_today") else "[ ]"
        print(f"  {i}. {mark} {h.get('name', 'Habit')} (streak: {h.get('streak', 0)})")


def print_status(data):
    habits, y_done = data["habits"], data["yesterday_done"]
    done, total = count_completed(habits), len(habits)
    status, diff, tip = evaluate_duel(done, total, y_done)
    sign = "+" if diff > 0 else ""
    mood_now = data["mood_logs"][-1].get("mood", "not set") if data["mood_logs"] else "not set"
    print("\n" + "=" * 64)
    print(f"Today: {done}/{total} | Yesterday: {y_done} | Duel: {status} ({sign}{diff})")
    print(f"Bar: {make_bar(done, total)} | Mood: {mood_now} | Wins: {data['duel_wins']} | Streak: {best_streak(habits)}")
    print(f"Tip: {tip}")
    print_habits(habits)
```

### Part 3 — Habit Management & `+/-` Input Parsing
Handles adding and deleting habits, parsing `+/-`/toggle inputs, and updating completion states and streaks. `add_habit()` checks for empty or duplicate names, `parse_plus_minus()` turns input like `1+ 2-` into commands, `set_habit_done()` and `mark_habits_flow()` update flags and streaks safely, and `delete_habit()` removes a selected habit with `.pop()`.

```python
def add_habit(data):
    name = " ".join(input("Enter habit name: ").strip().split())
    if not name:
        print("Error: habit name cannot be empty.")
    elif find_habit_index(data["habits"], name) != -1:
        print("Error: this habit already exists.")
    else:
        data["habits"].append({"name": name, "done_today": False, "streak": 0})
        save_data(data)
        print(f'{MASCOT}: Added "{name}".')


def parse_plus_minus(raw_text):
    tokens = raw_text.replace(",", " ").replace("+", " + ").replace("-", " - ").split()
    commands, pending = [], None
    for tok in tokens:
        if tok.isdigit():
            if pending is not None:
                commands.append((pending - 1, "toggle"))
            pending = int(tok)
        elif tok in ("+", "-"):
            if pending is not None:
                commands.append((pending - 1, tok))
                pending = None
            else:
                print(f'Error: sign "{tok}" has no habit number before it.')
        else:
            print(f'Error: invalid token "{tok}".')
    if pending is not None:
        commands.append((pending - 1, "toggle"))
    return commands


def set_habit_done(habit, make_done):
    was_done = habit.get("done_today") is True
    if make_done and not was_done:
        habit["done_today"], habit["streak"] = True, habit.get("streak", 0) + 1
        return True
    if not make_done and was_done:
        habit["done_today"] = False
        habit["streak"] = max(0, habit.get("streak", 0) - 1)
        return True
    return False


def mark_habits_flow(data, question="What did you do today? Mark with + or -:", require_valid=False):
    habits = data["habits"]
    if not habits:
        print(f"\n{MASCOT}: {question}\n  (No habits yet - choose 1 to add one)")
        return
    while True:
        print_habits(habits, f"{MASCOT}: {question}")
        raw = input("Enter e.g. '1 + 2 -', '1+', or Enter to skip: ").strip()
        if not raw:
            return
        cmds = parse_plus_minus(raw)
        if not cmds:
            print("Error: no valid habit marks entered. Try again.")
            continue
        out_of_range = [idx + 1 for idx, _ in cmds if idx < 0 or idx >= len(habits)]
        if out_of_range:
            bad_nums = ", ".join(f"#{n}" for n in out_of_range)
            print(f"Error: habit {bad_nums} does not exist. Choose from the available habits (1..{len(habits)}).")
            continue
        changed = 0
        for idx, action in cmds:
            h = habits[idx]
            target = True if action == "+" else False if action == "-" else not (h.get("done_today") is True)
            if set_habit_done(h, target):
                changed += 1
        if changed:
            save_data(data)
        print(f"{MASCOT}: Updated {changed} habit(s)." if changed else f"{MASCOT}: No changes.")
        if not require_valid or changed >= 0:
            return


def delete_habit(data):
    habits = data["habits"]
    if not habits:
        print("Error: no habits to delete.")
        return
    print_habits(habits, "Select habit number to delete")
    raw = input("Habit number: ").strip()
    if not raw.isdigit() or not (1 <= int(raw) <= len(habits)):
        print(f"Error: enter a valid number from 1 to {len(habits)}.")
        return
    removed = habits.pop(int(raw) - 1)
    save_data(data)
    print(f'{MASCOT}: Deleted "{removed.get("name", "Habit")}".')
```

### Part 4 — Mood Logging, Day Transitions & Weekly History
Manages mood logging, day transitions, Day #1 resets, and weekly mood history. `ask_mood()` validates choices `1-5` and saves an optional note, `start_new_day()` awards a duel win if yesterday was beaten and resets `done_today`, `reset_day_one()` clears progress or all habits, and `show_weekly_mood()` slices logs `[-7:]` and prints mood counts.

```python
def ask_mood(data, completed_count, question):
    while True:
        print(f"\n{MASCOT}: {question}")
        for i, m in enumerate(MOODS, 1):
            print(f"  {i}. {m}")
        ans = input("Choose 1-5: ").strip()
        if ans.isdigit() and 1 <= int(ans) <= len(MOODS):
            mood = MOODS[int(ans) - 1]
            break
        print(f"Error: option '{ans}' does not exist. Choose a number from 1 to {len(MOODS)}.")
    print(f"{MASCOT}: Want to share any thoughts or worries? (type or Enter to skip)")
    note = " ".join(input("Note: ").strip().split())
    day = len(data["mood_logs"]) + 1
    data["mood_logs"].append({"day": day, "mood": mood, "note": note, "completed_count": completed_count})
    print(f'{MASCOT}: Saved "{mood}" for Day #{day}.')


def start_new_day(data):
    done_before = count_completed(data["habits"])
    if data["habits"] and done_before > data["yesterday_done"]:
        data["duel_wins"] += 1
    ask_mood(data, done_before, "How was your day? Pick an option:")
    data["yesterday_done"] = done_before
    for h in data["habits"]:
        h["done_today"] = False
    save_data(data)
    mark_habits_flow(data, "What did you do today? Mark with + or -:", require_valid=True)
    print(f"\n{MASCOT}: Have a great day! See you in the next day!")


def reset_day_one(data):
    print(f"\n{MASCOT}: Start fresh from Day #1!\n  1. Reset days/progress (keep habits)\n  2. Full reset (clear habits too)")
    mode = input("Choose 1 or 2 (or Enter to cancel): ").strip()
    if mode not in ("1", "2"):
        print(f"{MASCOT}: Reset cancelled.")
        return
    if mode == "2":
        data["habits"] = []
    else:
        for h in data["habits"]:
            h["done_today"], h["streak"] = False, 0
    data["yesterday_done"], data["duel_wins"], data["mood_logs"] = 0, 0, []
    save_data(data)
    print(f"{MASCOT}: Reset complete! Back to Day #1.")


def show_weekly_mood(data):
    logs = data["mood_logs"]
    print(f"\n{MASCOT}: Mood & notes over the last week (up to 7 entries)")
    if not logs:
        print("  No mood entries yet.")
        input("\nPress Enter to return...")
        return
    recent, freq = logs[-7:], {}
    for entry in recent:
        m = str(entry.get("mood", "Okay"))
        freq[m] = freq.get(m, 0) + 1
        note_part = f" — \"{entry['note']}\"" if entry.get("note") else ""
        print(f"  Day {entry.get('day', '?')}: {m} (done: {entry.get('completed_count', 0)}){note_part}")
    print("Weekly counts:", ", ".join(f"{k}: {v}" for k, v in freq.items()))
    input("\nPress Enter to return...")
```

### Part 5 — Unit Checks & Main Loop
Runs unit checks and executes the main console menu loop. `run_tests()` checks key functions with `assert`, `main()` loads data, asks for initial mood, and loops through menu options `0-6`, and `if __name__ == "__main__":` starts the program when run directly.

```python
def run_tests():
    sample = [{"name": "running", "done_today": True, "streak": 1}, {"name": "reading", "done_today": False, "streak": 0}]
    assert count_completed([]) == 0 and count_completed(sample) == 1
    assert find_habit_index([], "running") == -1 and find_habit_index(sample, "  RUNNING ") == 0
    assert evaluate_duel(2, 2, 1)[0] == "AHEAD OF YESTERDAY" and evaluate_duel(0, 0, 0)[0] == "READY"
    assert parse_plus_minus("1 + 2 -") == [(0, "+"), (1, "-")] and parse_plus_minus("") == []
    assert make_bar(2, 4) == "[#####.....] 50%" and make_bar(0, 0) == "[..........] 0%"
    print("All tests passed!")


def main():
    data = load_data()
    ask_mood(data, count_completed(data["habits"]), "Hi! I'm Click. How is your mood?")
    save_data(data)
    while True:
        print_status(data)
        print("\n1.Add  2.Mark(+/-)  3.Delete  4.New day  5.Weekly mood  6.Day #1 reset  0.Exit")
        ch = input("Choose (0-6): ").strip()
        if ch == "1":
            add_habit(data)
        elif ch == "2":
            mark_habits_flow(data)
        elif ch == "3":
            delete_habit(data)
        elif ch == "4":
            start_new_day(data)
        elif ch == "5":
            show_weekly_mood(data)
        elif ch == "6":
            reset_day_one(data)
        elif ch == "0":
            save_data(data)
            print(f"{MASCOT}: Saved! See you in the next day!")
            break
        else:
            print("Error: enter a number from 0 to 6.")


if __name__ == "__main__":
    run_tests()
    main()
```

## Test Cases

| Test ID | Scenario | Input / Action | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| TC-01 | Add habit & duplicate check | Choose `1`, enter `"Read"`, then `"read"` | First habit added and saved; duplicate rejected with error | Pass |
| TC-02 | Mark habits (`+/-`) | Choose `2`, enter `"1 +"` | Habit #1 marked `[+]`, streak increases by 1, data saved | Pass |
| TC-03 | Invalid mark input | Choose `2`, enter `"99 +"` or `"abc"` | Error shown without crash; prompt repeats cleanly | Pass |
| TC-04 | Duel evaluation | Complete more habits than `yesterday_done` | Duel status updates to `AHEAD OF YESTERDAY` with positive diff | Pass |
| TC-05 | Start new day & mood log | Choose `4`, pick mood `2`, add note | Mood logged, `yesterday_done` updated, `done_today` reset | Pass |
| TC-06 | Corrupted JSON / exit | Corrupt JSON file, start app, choose `0` | Safe empty state loaded without crash; data saved on exit | Pass |