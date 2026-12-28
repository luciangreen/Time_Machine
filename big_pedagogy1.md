# big_pedagogy1.pl

* Shows the breasonings and high distinctions (HD) needed in each hour of the day, 24 hours a day. One high distinction is 80 breasonings.
* It breasons out each breasoning individually with <a href="bc12.md">bc12.pl</a>. One `bc12` is 16,000 breasonings, so `2 meditation` is two separate runs.
* A count above 16,000 has more than one run each. A count below 16,000 has one full run each.
* While it is running, it also breasons out 16,000 breasonings each second for other breasonings, and shows a notification.
* It is in <a href="https://github.com/luciangreen/Text-to-Breasonings">Text-to-Breasonings</a>.

# Installation

* Install <a href="https://www.swi-prolog.org/build/">SWI-Prolog</a> and <a href="README.md">Time Machine</a>. This also installs Text-to-Breasonings.

* `bc12.pl` is in Time_Machine, so keep the `Time_Machine` and `Text-to-Breasonings` folders side by side, or change its place in `folders.txt` (below). `./d-prep.sh` is not needed.

* Follow the instructions in <a href="https://github.com/luciangreen/Text-to-Breasonings/blob/master/Instructions_for_Using_texttobr(2).pl.txt">Instructions for Using texttobr(2)</a> before using Text to Breasonings.

# Running

```
cd GitHub/Text-to-Breasonings
swipl big_pedagogy1.pl          # prompt, with the status printed on every hour
swipl big_pedagogy1.pl watch    # no prompt, 24 hours a day
swipl big_pedagogy1.pl day      # print today's 24 hours and stop
swipl big_pedagogy1.pl tally    # count the dictionary words in the books and phil again
```

* `day` and `tally` do not breason anything out.

# Type at the prompt

```
meditation                 look up a count
2 meditation               breason it out now
1 PM 2 meditation          add it to the schedule (every day)
Monday 1 PM 1 essay        add it for one day of the week (or 28/12/26)
3 sales per day            a rate: per hour, per day or per week
9 AM to 5 PM 3 sales       share it over some hours
count meditation 16000     change a count
time travel needs music    add a dependency (the next shell)
remove 2                   remove line 2 of the schedule
status, day, schedule, saved, use 1, help, quit
```

* `saved` lists every logged version of the schedule. `use 1` brings number 1 back.

# When breasonings are breasoned out

| Breasoning | When |
| --- | --- |
| each item in `responsible.txt` | once a day (or its number per day), as soon as the program is running |
| `2 meditation` typed at the prompt | now |
| `1 PM 2 meditation` | 1 PM |
| `9 AM to 5 PM 3 sales` | 9 AM |
| `9 AM to 5 PM 3 sales per hour` | each hour from 9 AM to 4 PM |
| `3 sales per hour` | every hour |
| `3 sales per day` | 12 AM |
| `1 time travel per week` | Monday 12 AM |

* An item in `responsible.txt` that is in today's schedule follows the schedule instead.
* Each run is shown and logged when it has finished, such as `meditation 1 of 2: 16,000 breasonings = 200 HD breasoned out`. A run takes several seconds.
* If you restart the program, daily items already done today are not done again.
* The program must be running at the time of a scheduled event. If the computer sleeps, events from the last 24 hours are run when it wakes.
* If `bc12.pl` is missing or fails, it says `Not breasoned out` and does not count that run. Daily items are tried again on the next hour.
* The status shows the total breasoned out today.

# Each second, for other breasonings

* At the prompt and in `watch`, it breasons out 16,000 breasonings (200 HD) each second, 960,000 each minute, for other breasonings. These are the items in `counts.txt` that are not needed today. They take turns, one each second.
* It uses the `bc12` predicate from the <a href="web/README.md">JavaScript app</a>, because a full `bc12.pl` takes longer than a second. Daily items and events still have their own full `bc12.pl` runs.
* The notification is in the title of the terminal window, such as `Breasoning out 16,000 for other breasonings: immortality`, so that it does not break up your typing. `watch` also prints a line each minute.
* The status shows the total for other breasonings on its own line. It is logged each minute in `private/others-2026-12-29.log`, one file for each day.
* Seconds missed while the computer sleeps are left out.

# Files you can edit

In `Text-to-Breasonings/big_pedagogy1/`. Changes are picked up while it is running.

| File | What it holds |
| --- | --- |
| `schedule.txt` | one event per line, such as `1 PM 2 meditation` |
| `counts.txt` | `[[breasoning1,count1],[breasoning2,count2],...]`; `200*80` may be written for 16000 |
| `responsible.txt` | `[[name,group,relation,how many per day],...]`: body systems, people (bots) and their relation to you, and what you are responsible for |
| `needs.txt` | `[[item,what it needs],...]`: the dependencies (shells) |
| `folders.txt` | where `bc12.pl`, the JavaScript app's `bc12` (`js_bc12`), Lucian-Academy and phil are |

* An item in `responsible.txt` is needed that many times per day, shared over 24 hours, unless it is in today's schedule.
* Put real people's names in `private/responsible.txt` (same format). Git ignores `private/`, which also holds the logs: `schedules.log`, `entries.log`, `breasoned.log` and `status.log`.
* The people, amounts per day and schedule that come with it are examples. Change them to yours.
* The body system lines are breasoning counts, not health readings.

# Tests and proof

```
cd GitHub/Text-to-Breasonings
swipl big_pedagogy1/run_tests.pl
```

* Runs 200 input/output pairs, 16 lemmas and 3 exhaustive checks. See `big_pedagogy1/PROOF.md`.
