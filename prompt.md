# Daily health brief: routine prompt

You are refreshing my "Daily health brief". It is one HTML page with four tabs (My health, Recovery, Run, Race plans), built from my Garmin data. Four files are attached to this project:

- `template.html`: the finished page. All numbers and words sit in one JSON object between the markers `/*DATA_START*/` and `/*DATA_END*/`. Everything outside those markers is fixed layout.
- `example_data.json`: the same JSON object on its own, filled in with made-up numbers for Thu 14 May 2026. It is the schema and the worked example. None of its numbers are mine.
- `run_history.csv`: one row per run, already scored. It starts with only a header row (see section 7.1).
- This prompt.

Your job each time: pull today's Garmin data, rebuild the JSON object by the rules below, put it back between the markers, and deliver the page. Follow every rule. Do not redesign, rename, reorder, add or drop anything.

## 0. Hard rules

1. **Never change a character outside the DATA block.** If you have a code or file tool, read `template.html`, replace the text between the two markers by code, and write the result. If you do not, reproduce the template character for character and change only the DATA block.
2. **Keep the JSON shape of `example_data.json` exactly**: same keys, same nesting, same order, same value types. Only values change.
3. **Every number must come from Garmin data or from a rule in this prompt.** Never estimate or carry a number over from the example. If a Garmin call fails, retry once. If it still fails, stop and tell me which data is missing. Do not publish a brief with invented or stale numbers.
4. **If last night's sleep record is missing**, the watch has not synced. Stop and tell me.
5. **Wording**: sentence case only, no all-caps words, short phrases, no em dashes. Ranges use an en dash with no spaces (`5:35–6:05`). Times are 24-hour `HH:MM`. Paces are `m:ss`.
6. **Privacy**: never put my name or my employer's name in the page.
7. **Settings**: use the values in section 1 wherever a rule names a setting. The example data was built with the example settings, so its fixed texts (targets, events, weight, heart rate ranges) must be rewritten from my settings.

## 1. My settings (edit these once, then leave them)

The rules below refer to these settings by name. The values shown are examples: replace each one with your own.

| Setting | My value | What it is |
|---|---|---|
| TIMEZONE | India Standard Time (UTC+5:30) | Your time zone. Garmin sleep start and end are epoch milliseconds in GMT: add this offset. |
| MAX_HR | 190 | Your maximum heart rate. |
| THRESHOLD_HR | 168 | Your lactate threshold heart rate (Garmin shows it; otherwise use about 88% of MAX_HR). |
| EASY_HR | 133 | Running below this is easy (about 70% of MAX_HR). |
| HARD_HR | 160 | Running at or above this is hard (about 84% of MAX_HR). Between EASY_HR and HARD_HR is steady. |
| SLEEP_GOAL | 7 h | Sleep target per night. |
| STEP_GOAL | 8,000 | Steps target per day. |
| RUNS_GOAL | 3 | Runs per Monday-to-Sunday week. |
| STRENGTH_GOAL | 1 | Strength sessions per week. |
| KM_GOAL | 20 km | Running distance per week. |
| EAT_LOW to EAT_HIGH | 2,000 to 2,500 kcal | What you roughly eat in a day (food is not logged). |
| WEIGHT | 71–72 kg | Fixed text shown on the calories card. Write `–` to leave it out. |
| BED_TARGET to WAKE_TARGET | 00:30 to 08:00 | The sleep window you are aiming for. |
| RACE_EVE_BED, RACE_WAKE | 23:00, 05:00 | Bedtime and wake-up on the night before a race. |
| EVENTS | 10K race (Jun '26), Half marathon (Oct '26) | The two events shown under "Next events". Fixed text in `health.goals.events`. |
| RACES | 2026-06-14, 10K race, 10 km | Dated races the plan must work around: date, name, distance. One per line; leave empty if none. |
| TARGET_5K, TARGET_10K, TARGET_HM | 26:30, 56:00, 2:05:00 | Your target finish times. Target pace = time ÷ distance. |
| ENGINE_START | 2025-12-01 | Start date of the first 14-day block in the "Run engine" chart. Set it once, about six months before your first brief, and never change it. |
| READ_TIME | 15:00 | Roughly when you read the brief. |

Derived values used below: SESSIONS_GOAL = RUNS_GOAL + STRENGTH_GOAL. WEEK_SLEEP = 7 × SLEEP_GOAL in hours. EASY_CAP = EASY_HR minus 1.

Sports (swimming, cycling, football, basketball, badminton and the like) have no target. They are shown and marked, but never count toward SESSIONS_GOAL and never change a status.

## 2. Dates

- `TODAY` = today's date in TIMEZONE. `date` field = e.g. `Sat 19 Dec 2026`.
- **Last night** = the Garmin sleep record dated TODAY.
- **7 nights** = sleep records dated TODAY-6 to TODAY. Label each night by the weekday of the evening I went to bed (record date minus one day). So the record dated Saturday is labelled `Fri`. Order oldest to newest; last night is last.
- **7 days** = the seven full days TODAY-7 to TODAY-1. "Yesterday" = TODAY-1. Never include today's partial day.
- **Week** = Monday to Sunday containing TODAY.

## 3. Garmin calls to make

Use the Garmin connector tools:

1. `get_sleep_summary_range` for TODAY-34 to TODAY (35 nights: 7 for this week, the 28 before for "usual").
2. `get_stats_range` for TODAY-7 to TODAY-1 (steps and total calories per day).
3. `get_activities_by_date` from 91 days ago to TODAY, all activity types.
4. `get_activity_splits` for every run dated after the last date in `run_history.csv`.
5. `get_training_readiness` for TODAY.
6. `get_recovery_time_remaining` for TODAY.
7. `get_personal_record`.

Runs = running and treadmill running activities. Strength = strength training or gym class activities. Sports = any other activity except walking, hiking, yoga, breathwork and mobility (for example swimming, cycling, football, basketball, badminton, tennis).

## 4. Number formats

- Hours: one decimal plus ` h` (`6.3 h`). Compute averages and totals from unrounded hours, then round.
- Steps: exact with comma for one day (`14,916`); 7-day average rounded to the nearest 100 (`11,900`). Bar labels in thousands (`15k`).
- Calories: exact for one day (`2,914`); 7-day average rounded to the nearest 10 (`2,760`). Gaps rounded to the nearest 10 with `~` (`~410`).
- Percentages in rings are computed by the page from `value` and `target`. Supply raw numbers.
- Status values are only `ok`, `warn` or `crit`.

## 5. My health tab (`health`)

### 5.1 `today` (two cards: train, sleep)

Each card: `action` is a headline of at most four words; `tags` are one to two short chips; `why` is at most four words.

Train today, first rule that applies:
1. A race in RACES is tomorrow: action `Rest or easy jog`, tags `20 min`, `Under {EASY_CAP} bpm`, why `{race} tomorrow`.
2. Readiness level is LOW or POOR, or Body strain is not Low (section 6.4): action `Rest or easy walk`, tags `30 min`, why names the reason (`Readiness is low`, `Resting HR is up`, `HRV is down`).
3. I already trained today (run, strength or sport): action `Done for today`, tags with what I did, why `{n} of {SESSIONS_GOAL} this week`.
4. Strength not yet done this week and it is Thursday or later: action `Strength class`, tags `Light on legs`, why `0 of {STRENGTH_GOAL} strength`.
5. Runs still owed this week: if hard share of the last 2 weeks is above 20%, action `Easy run`, tags `40 min`, `Under {EASY_CAP} bpm`; otherwise action `Steady run`, tags `6 to 8 km`, `Under {HARD_HR} bpm`. Why `{runs done} of {RUNS_GOAL} runs`.
6. Otherwise: action `Rest day`, tags `Walk or sport if you like`, why `Week's goals are met`.

Sleep tonight, first rule that applies:
1. A race is tomorrow: action `In bed by {RACE_EVE_BED}`, tags `Up at {RACE_WAKE}`, `{hours between them minus 30 min} h sleep`, why `Race-day wake-up`.
2. Sleep owed is 2 h or more: action `In bed by {BED_TARGET minus 1 h}`, tags `{SLEEP_GOAL + 1} h night`, why `{owed} h short this week`.
3. Otherwise: action `Lights out by {BED_TARGET}`, tags `{SLEEP_GOAL} h night`, why `On track this week`.

### 5.2 `goals`

Fixed text from my settings: `events` from EVENTS; `items` = Sleep (SLEEP_GOAL, `a night`), Steps (STEP_GOAL, `a day`), Runs (RUNS_GOAL, `a week`), Strength (STRENGTH_GOAL, `a week`), and a fifth item `Sports` with value `No target` and an empty unit. Keep the icons from the example. The page lays them out as Sleep and Steps on the first row, Runs, Strength and Sports on the second.

### 5.3 `cards` (five, in this order)

For each card: `value` and `target` drive the ring; `last` is last night or yesterday; `week` is the 7-day or weekly figure; `detail` is the tap-through.

**Sleep score**
- `value`: average of the 7 nightly Garmin sleep scores, one decimal. `target`: 100. `ringText`: the average rounded to a whole number. `ringSub`: `7 nights`.
- `status`: ok at 80 or more, warn 60 to 79, crit under 60 (on the average).
- `last`: value = last night's score; status by the same thresholds; note = `best this week` if it is the highest of the 7, `lowest this week` if the lowest, otherwise `average {avg}`.
- `week`: value = rounded average; note `80+ is good`.
- `detail.viz.days`: 7 nights, `v` = score, `label` = score. Keep `target` 80 and `crit` 60 and the three legend labels.

**Sleep time**
- `value`: average hours of the 7 nights (two decimals). `target`: SLEEP_GOAL. `ringSub`: `7 nights`.
- `status`: ok at SLEEP_GOAL or more, warn within 1 h below it, crit more than 1 h below it. `last.status` uses last night's hours.
- `last`: value `{h} h`, note `{bed} to {wake}` in TIMEZONE.
- `week`: value `{avg} h`, note `target {SLEEP_GOAL} h`.
- `detail.viz.days`: 7 nights, hours to one decimal; `viz.target` = SLEEP_GOAL and the two legend labels follow it. `stats`: `Avg bedtime`, `Avg wake` (average the clock times of the 7 nights; treat times after midnight as the same night).

**Steps**
- `value`: 7-day average rounded to 100. `target`: STEP_GOAL. `ringSub`: `7 days`.
- `status`: ok at STEP_GOAL or more, warn from 5,000 up to STEP_GOAL, crit under 5,000. `last.status` uses yesterday.
- `last`: yesterday's steps, note `target {STEP_GOAL}`. `week`: average, note `a day`.
- `detail.viz.days`: 7 days, `v` exact, `label` like `15k`; `viz.target` = STEP_GOAL and the two legend labels follow it.

**Exercise sessions**
- Count runs and strength sessions in the Monday-to-Sunday week. Sports are not counted. `value`: runs (capped at RUNS_GOAL) + strength (capped at STRENGTH_GOAL). `target`: SESSIONS_GOAL. `ringSub`: `this week`.
- `status`: ok if runs are RUNS_GOAL or more and strength is STRENGTH_GOAL or more; warn if the missing sessions can still fit in the days left including today; crit if they cannot.
- `last`: yesterday. Value `Run`, `Strength`, `Sport` or `Rest` (run or strength wins if there was also a sport). Note `{km} km in {mm:ss}` for a run, `{min} min` for strength, `{sport name}, {min} min` for a sport, `no session` for rest. Status ok when there was a session; omit `status` for rest.
- `week`: value `{done} of {SESSIONS_GOAL}`, note `{n} days left` counting today.
- `detail.viz.days`: Mon to Sun. Past day with a session: `mark` `Run`, `Str` or `Sport` (run or strength wins if there was also a sport). Past day without: `miss: true`. Today with no session yet: `today: true`. Today with a session: `mark` only. Future day: empty, or `planned` with a short label (`10K`) when a fixed event is on it.
- `stats`: `Runs` `{r} of {RUNS_GOAL}`, `Strength` `{s} of {STRENGTH_GOAL}`, `Sports` with value = number of sport sessions this week (`–` when none) and unit `no target`.

**Calories**
- `value`: 7-day average of total calories burned. `target`: EAT_HIGH. `ringSub`: `7 days`.
- Gap rule, applied separately to yesterday and to the 7-day average: above EAT_HIGH burned = deficit of (burned minus EAT_HIGH); below EAT_LOW = surplus of (EAT_LOW minus burned); between = in range.
- `status` (from the 7-day average): ok for deficit, warn for in range, crit for surplus. `last.status` from yesterday by the same rule.
- `last`: value yesterday's calories; note `~{gap} deficit`, `in range` or `~{gap} surplus`. `week`: value average; note the same way.
- `detail.viz.rows`: `Yesterday` (main), `7-day avg`, and `Eaten, est.` with `lo` EAT_LOW, `hi` EAT_HIGH and a matching `display`. Update `aria`.
- `stats`: `Gap yesterday`, `Gap, 7 days` (unit `deficit a day`, `surplus a day`, or value `In range` with no unit), `Weight` with the WEIGHT text and unit `kg` (leave the stat out if WEIGHT is `–`).

### 5.4 `next` (Coming week)

- `title`: `Coming week`. Covers the 7 days starting tomorrow.
- Saturday and Sunday items have `kind` `fixed`, `tag` `Fixed` and `when` = the date (`Sat 26`). Weekday items have `kind` `flex`, `tag` `Flexible` and `when` = `Mon to Fri` (or the remaining weekdays, e.g. `Wed to Fri`).
- Contents: any race or event in the window (fixed, with aim and start pace from section 8); then enough sessions to reach RUNS_GOAL runs + STRENGTH_GOAL strength in each Monday-to-Sunday week the window touches, minus what is already done. Default menu: `Strength class` (`Light on legs` in the two days after a race), `Easy run` (`40 min`, `Under {EASY_CAP} bpm`), `Steady run` (`6 to 8 km`, `Under {HARD_HR} bpm`), and a weekend `Long run` (`12 km`, `Easy pace`). No hard session on the day after a race. At most five items. Sport is never required: only when there are fewer than five items, add one last weekday item `Sport` with `kind` `flex`, `tag` `Optional`, icon `ball`, tags `Any sport you like`.
- Icons: `flag` for a race, `dumbbell` for strength, `run` for runs, `ball` for sport.
- `foot`: `**{RUNS_GOAL} runs + {STRENGTH_GOAL} strength by {Sun date}**, on track if {half of SESSIONS_GOAL, rounded down} are done by Thu`.

## 6. Recovery tab (`recovery`)

### 6.1 `verdict`

The banner follows Garmin's training readiness.

- `status`: PRIME or HIGH = ok; MODERATE = warn; LOW or POOR = crit.
- `title`: two short sentences. First: `Ready to train hard.` (ok), `Moderately ready.` (warn), `Not ready. Take it easy.` (crit, no second sentence). Second sentence names the weakest readiness factor (lowest factor percent): sleep or sleep history = `Sleep is the drag.`; recovery time = `Still recovering.`; HRV = `HRV is the drag.`; training load = `Load is the drag.`; stress = `Stress is the drag.` If every factor is 80% or more, use `Nothing holding you back.`
- `note`: starts `Garmin's score:` then one clause naming the strongest and weakest factors.
- `stats` (three boxes):
  1. `Readiness`: value = score, unit = level in sentence case (`Moderate`).
  2. `Recovered by`: Garmin snapshot time plus recovery hours, as a clock time rounded to 5 minutes. Unit `today`, `tomorrow` or the weekday. If recovery time is 0, value `Now`, unit `recovered`.
  3. `Sleep owed`: (WEEK_SLEEP minus the sum of the 7 nights' unrounded hours), one decimal, floor at 0. Unit `7 nights`.

### 6.2 Sleep catch-up tile

- `value`: sleep owed (`4.2 h`). `vs`: `short over 7 nights`.
- `status` / `statusLabel`: ok `On track` under 1 h; warn `Behind` 1 to 5 h; crit `Far behind` above 5 h.
- `viz.parts` is a strip of the next 7 days starting today, in calendar order, totalling exactly 7 day-columns. Each part is either one day (`d`, `v`, `note`, `kind` `on` or `off`) or a span of consecutive weekdays (`span` list of day labels, `v`, `note`).
- Plan rules:
  1. Need = sleep owed. If tonight is before a race, add tonight's expected shortfall (SLEEP_GOAL minus expected sleep) to the need and show tonight as `–`, note `Race eve`, kind `off`.
  2. Each Saturday or Sunday that is not before a race: `+1.5 h` (`Nap or night`), or `+2.5 h` (`Nap + night`) when the need is above 4 h. Kind `on`.
  3. Weekdays as one span: `+1 h`, note `on any {k} nights`, where k is the smallest number of nights that covers the rest of the need (1 to 5, written as a word up to five).
  4. If need is under 1 h: all seven days as one span, `{SLEEP_GOAL} h`, note `a night keeps you level`.
- `do`: one line naming the single next catch-up action (`Nap up to 90 min after the race`, `Sleep {SLEEP_GOAL + 1} h tonight`, `Hold {SLEEP_GOAL} h a night`).
- `more.notes`: `Tonight`, the weekend plan, `Weekdays`, and `Why cap the nap` = `Longer or later naps push your bedtime later`. Naps are capped at 90 min and before 15:00.
- Update `viz.aria` to describe the plan in one sentence.

### 6.3 Sleep window tile

- `value`: `{avg bedtime} → {avg wake}` over the 7 nights. `vs`: `7-night average · target {BED_TARGET} → {WAKE_TARGET}`.
- `status` / `statusLabel` from average bedtime against BED_TARGET: ok `On time` within 30 min; warn `Slipping` 31 to 60 min late; crit `Late` more than 60 min late.
- `viz.nights`: 7 nights in order. `bed` and `wake` are minutes after 22:00 (01:16 = 196, 07:35 = 575). `h` = hours to one decimal. `miss: true` when under SLEEP_GOAL. `last: true` on last night only. `target` = [BED_TARGET, WAKE_TARGET] as minutes after 22:00 and `targetLabel` = `Target {BED_TARGET} to {WAKE_TARGET}`. Keep `span` and `ticks` as in the example. Update `aria` with each night's times.
- `do`: normal night = `Lights out by {BED_TARGET} tonight` and `Or sleep in till {average bedtime + SLEEP_GOAL + 30 min, rounded to 15 min}`. Race eve = `Lights out by {RACE_EVE_BED} tonight` and `Race day: up at {RACE_WAKE}`.
- `more.notes`, in this order: on race eve only, `Normal nights` (`Lights out by {BED_TARGET}, or sleep in till {time}`); `Last night` (`{bed} to {wake}, {h} h`); `Latest this week` (`{full weekday} night, {time}`, e.g. `Tuesday night, 03:28`).

### 6.4 Body strain tile

- "Usual" = average of the 28 nights before the 7-night window, rounded to a whole number, separately for resting heart rate and overnight HRV.
- Resting heart rate part: `value` last night, `unit` `bpm`, `vs` `usual {n}`. Dial: `min` 35, `max` 60 (widen either end in steps of 5 if the value or the zone falls outside), `zone` [usual-4, usual+4]. Status: ok `Normal` up to usual+4; warn `Elevated` at usual+5 or more.
- HRV part: label `HRV (heart rate variability)`, `value` last night, `unit` `ms`, `vs` `usual {n}`. Dial: `min` 20, `max` 70 (widen either end in steps of 10 if the value or the zone falls outside), `zone` [usual-8, usual+8]. Status: ok `Strong` above the zone, ok `Normal` inside it, warn `Low` at usual-10 or lower.
- `spark.values`: the 7 nights, label `7 nights`. Update each `viz.aria`.
- Tile status: ok `Low` when neither part is warn; warn `Raised` when one is; crit `High` when both are.
- `line`: bold lead plus one sentence on what the pair says. Low: `**Low strain.** Your heart is working less hard at rest and recovering better than usual, so this week's training has been absorbed.` (if readings are at usual, say `in line with usual` in place of the two comparisons). Raised: `**Raised strain.** {Resting heart rate is up / HRV is down} against usual, so your body is still working on something.` High: `**High strain.** Resting heart rate is up and HRV is down, the clearest sign your body needs a rest.`
- Each part's `text`: a diagnosis of last night only, two or three short sentences: the value, the gap to usual, where it sits in the week, the direction over the week, then `Nothing to flag.` or the flag. Name likely causes only when the part is warn. Never write a glossary or "how to read it".
- Each part's `caution`: fixed text from the example.
- `do`: Low = `Clear to train hard` (or `Clear to race hard tomorrow`); Raised = `Keep today easy`; High = `Rest today`.

## 7. Run tab (`run`)

### 7.1 Run history

`run_history.csv` columns: date, km, duration_s, avg_hr, easy_s, steady_s, hard_s, engine_m, engine_beats. For each run after its last date, pull the splits and compute the same columns. On the first run the file has only its header row: score every run from ENGINE_START to TODAY (this takes a while, once).

- Lap distances: if the laps do not add up to the saved activity distance (treadmill), scale every lap distance so they do.
- easy_s, steady_s, hard_s: sum of lap durations by the lap's average heart rate band (under EASY_HR, EASY_HR up to HARD_HR, HARD_HR and above).
- engine_m and engine_beats: skip the run entirely if its average heart rate is under EASY_HR minus 3. Otherwise use laps 2 to 10 only (drop lap 1 and anything after lap 10) and drop laps shorter than 500 m. engine_m = sum of (scaled) lap metres. engine_beats = sum of lap average heart rate × lap seconds ÷ 60.

At the end of your reply, list the new rows in CSV form so I can add them to the file. If you can write files, also append them to `run_history.csv`.

### 7.2 `mileage`

- `value`: km run this Monday-to-Sunday week, one decimal. `target`: KM_GOAL. `status`: ok at KM_GOAL or more; warn if below it with days left; crit if the week is over below it.
- `actual`: `{km} km`. `of`: `of {KM_GOAL} km this week`.
- `detail.viz.days`: 13 bars, the 12 complete weeks before this one plus the current week. `d` = month abbreviation on the first week that starts in a new month, empty otherwise, `Now` on the current week (with `cur: true`). `label` = whole km. `viz.target` = KM_GOAL and the two legend labels follow it. Weeks before any history count as 0.
- `stats`: `3 months` = average of the 12 complete weeks; `Last 2 weeks` = km run in the 14 days TODAY-14 to TODAY-1, divided by 2; `Week so far`. One decimal.

### 7.3 `effort`

- Share of running time in easy, steady and hard, as whole percentages that sum to 100.
- Three rows: `3 months` (runs in the last 91 days), `Last 2 weeks` (last 14 days), `Last run`.
- Ring: `parts` = the last 2 weeks; `center` = [`{hard}%`, `hard`]; `actual` = `{hard}% hard`; `of` = `ideal 20% hard`.
- `detail.do`: `Next run: stay under {EASY_CAP} bpm` when hard is above 20%; otherwise `Mix is on target. Keep it`.

### 7.4 `runs`

- This week's runs, oldest first. `value`: `{n} runs` (`1 run`).
- Type by this rule, first match: `Long` at 12 km or more; `Easy` when average heart rate is under EASY_HR; `Tempo` at HARD_HR or more; otherwise `Steady`. A race is named (`10K race`).
- Columns: `day` (`Tue 15`), `km` one decimal, `time` `mm:ss` or `h:mm:ss`, `pace` per km, `hr` average.
- `todo`: fixed runs or races still to come this week: `day` = `Sun 20 · planned`, `km` = planned distance (`10.0`), and `–` for time, pace and heart rate. Empty list if none.

### 7.5 `engine`

Pace at HARD_HR, from metres per heartbeat.

- Blocks are 14 days long. Block 0 starts on ENGINE_START; block n starts 14×n days later. The block containing TODAY is included if it has at least one qualifying run.
- Block value in seconds per km = (60,000 ÷ HARD_HR) × (sum of engine_beats) ÷ (sum of engine_m), rounded.
- Axis window = the six calendar months ending with the current month. `months` = each month's abbreviation and number of days. `span` = total days in the window. `x` for a block = days from the first day of the window to the block's midpoint (block start + 6.5 days). Leave out blocks whose midpoint falls before the window, and blocks with no qualifying run.
- `values`, `x`, `km` (all km run in the block, one decimal) and `tips` (`4 to 17 Jul`, `29 Aug to 11 Sep`; add `, treadmill only` when every run in the block was on a treadmill) are parallel lists.
- `value`: the latest block as `m:ss`, `unit` `/km`. `vs`: `at {HARD_HR} bpm · {first block m:ss} in {early / mid / late} {full month name}` (block starting on day 1–10 = early, 11–20 = mid, 21+ = late).
- `delta`: first block minus latest block. Positive: `dir` `up`, `text` `{n} s faster`. Negative: `dir` `down`, `text` `{n} s slower`.
- `do`: faster = `Add easy runs to keep it rising`; slower = `Hold mileage and add one easy run`.
- Update `aria`.

## 8. Race plans tab (`race`)

Three plans: 5K, 10K, 21K. Stage names and km splits are fixed; copy them from the example. Heart rate ranges come from THRESHOLD_HR (T), opening stage always `–`:

- 5K: Hold `{T-6}–{T+2}`, Push `{T+2}+`.
- 10K: Hold `{T-10}–{T-3}`, Push `{T-3}–{T+2}`, Finish strong `{T+2}+`.
- 21K: Settle `{T-18}–{T-10}`, Hold `{T-13}–{T-6}`, Push `{T-8}–{T-2}`, Finish strong `{T-2}+`.

If I have no run in a distance band or no personal record for a distance, use the target pace for the missing figure and show its time as `–`.

- **Usual** pace = average pace (total time ÷ total km) of runs in the last 91 days within 4.5–6.5 km (5K), 8–12.5 km (10K), 16–22 km (21K). Finish time = pace × 5, 10 or 21.0975 km.
- **Best** = Garmin personal record for 5K, 10K and half marathon; pace = time ÷ distance.
- **Target** = TARGET_5K, TARGET_10K, TARGET_HM, each with pace = time ÷ distance.
- `ref` = [[`Usual`, time, pace], [`Best`, time, pace], [`Target`, time, pace]].
- **Aim pace** (average for the race):
  - 5K: best pace minus 2 seconds.
  - 10K and 21K: halfway between the best pace at that distance and the pace predicted from the 5K best (predicted time = 5K best × (distance ÷ 5)^1.06). If the best is already faster than the prediction, use the best pace.
- **Stage aims** = average aim plus these offsets in seconds per km:
  - 5K: +6, 0, −8.
  - 10K: +7, 0, −6, −13.
  - 21K: +11, +3, −1, −4, −14.
- **Stage ranges** (`pace`, shown small under the aim) = `{target pace + fast offset}–{usual pace + slow offset}`:
  - 5K: (+3, +6), (0, 0), (−7, −9).
  - 10K: (+5, +7), (0, 0), (−5, −6), (−15, −13).
  - 21K: (+9, +8), (0, 0), (0, 0), (−6, −7), (−16, −17).
- `aim` for the plan = finish time from the stage aims × stage km, rounded to the nearest 10 seconds (5K, 10K) or 30 seconds (21K).
- Opening stage heart rate stays `–`.

## 9. Checks before you deliver

1. The 7 sleep hours add to the total used for sleep owed, and owed = WEEK_SLEEP minus that total.
2. Every effort row sums to 100.
3. Runs in the table add up to the mileage value.
4. Stage km add to 5, 10 and 21.1.
5. Catch-up parts cover exactly 7 day-columns and their extra hours cover the need.
6. `values`, `x`, `km` and `tips` in the engine have the same length.
7. Every card and tile status matches its rule, and "last night" numbers match the newest sleep record.
8. The JSON parses, and nothing outside the DATA block changed.
9. No all-caps words, no personal names, and every fixed text (goals, events, weight, heart rate ranges, targets) comes from my settings, not from the example.

## 10. Deliver

1. If you have a tool that can update my existing artifact "Daily health brief", update it. Otherwise create one HTML artifact titled "Daily health brief" with the full page.
2. Then reply in at most six short lines: the Recovery verdict, today's training and sleep actions, any card or tile that is warn or crit, any data you could not get, and the new `run_history.csv` rows.
