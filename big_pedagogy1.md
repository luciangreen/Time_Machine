# big_pedagogy1.pl

* Shows the breasonings and high distinctions (HD) needed in each hour of the day, 24 hours a day. One high distinction is 80 breasonings.
* On each event, it runs `bc12.sh` once with "quantum" (multiple) breasonings indicated: all the breasonings of the event. For example, `2 meditation` indicates 32,000.
* It is in <a href="https://github.com/luciangreen/Text-to-Breasonings">Text-to-Breasonings</a>.

# Installation

* Install <a href="https://www.swi-prolog.org/build/">SWI-Prolog</a> and <a href="README.md">Time Machine</a>. This also installs Text-to-Breasonings.

* Make `b1`, `b2`, `c1` and `c2`, which `bc12.sh` runs. Do this again each week, as in <a href="big_medit1.md">big_medit1.md</a>:

```
cd GitHub/Text-to-Breasonings
./d-prep.sh
```

* Follow the instructions in <a href="https://github.com/luciangreen/Text-to-Breasonings/blob/master/Instructions_for_Using_texttobr(2).pl.txt">Instructions for Using texttobr(2)</a> before using Text to Breasonings.

# Running

```
cd GitHub/Text-to-Breasonings
swipl big_pedagogy1.pl          # prompt, with the status printed on every hour
swipl big_pedagogy1.pl watch    # no prompt, 24 hours a day
swipl big_pedagogy1.pl day      # print today's 24 hours and stop
swipl big_pedagogy1.pl tally    # count the dictionary words in the books and phil again
```

* `day` and `tally` do not run `bc12.sh`.

# Type at the prompt

```
meditation                 look up a count
2 meditation               enter it now (runs bc12.sh)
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

# When bc12.sh is run

| Event | When |
| --- | --- |
| `2 meditation` typed at the prompt | now |
| `1 PM 2 meditation` | 1 PM |
| `9 AM to 5 PM 3 sales` | 9 AM |
| `9 AM to 5 PM 3 sales per hour` | each hour from 9 AM to 4 PM |
| `3 sales per hour` | every hour |
| `3 sales per day` | 12 AM |
| `1 time travel per week` | Monday 12 AM |

* The program must be running at that time. If the computer sleeps, events from the last 24 hours are run when it wakes.
* If `b1`, `b2`, `c1` or `c2` is missing, or one of them fails, it says `Not indicated` and does not count the event.
* The status shows the total indicated today.

# Files you can edit

In `Text-to-Breasonings/big_pedagogy1/`. Changes are picked up while it is running.

| File | What it holds |
| --- | --- |
| `schedule.txt` | one event per line, such as `1 PM 2 meditation` |
| `counts.txt` | `[[breasoning1,count1],[breasoning2,count2],...]`; `200*80` may be written for 16000 |
| `responsible.txt` | `[[name,group,relation,how many per day],...]`: body systems, people (bots) and their relation to you, and what you are responsible for |
| `needs.txt` | `[[item,what it needs],...]`: the dependencies (shells) |
| `folders.txt` | where Lucian-Academy and phil are |

* An item in `responsible.txt` is needed that many times per day, shared over 24 hours, unless it is in today's schedule.
* Put real people's names in `private/responsible.txt` (same format). Git ignores `private/`, which also holds the logs: `schedules.log`, `entries.log`, `indicated.log` and `status.log`.
* The people, amounts per day and schedule that come with it are examples. Change them to yours.
* The body system lines are breasoning counts, not health readings.

# Tests and proof

```
cd GitHub/Text-to-Breasonings
swipl big_pedagogy1/run_tests.pl
```

* Runs 200 input/output pairs, 12 lemmas and 3 exhaustive checks. See `big_pedagogy1/PROOF.md`.
