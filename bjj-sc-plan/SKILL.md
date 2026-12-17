---
name: bjj-sc-plan
description: Build a periodised strength and conditioning plan for a BJJ athlete from their schedule, training load, lifts, weight, goals and competition date.
---

# BJJ Strength & Conditioning Plan Builder

Use this when a coach asks for an S&C programme for a Brazilian jiu-jitsu athlete. The output is a week-by-week plan the coach can hand to the athlete.

## 1. Intake

Ask for anything not already given. Ask in one compact message, not one question at a time. Required items are marked; for the rest use the default shown if the coach doesn't know.

**Athlete basics**
1. Name, age, training age (years lifting, years BJJ, belt)
2. Bodyweight now, and target weight class if competing *(required)*
3. Injuries or movements to avoid (default: none)

**Schedule and load**
4. S&C days per week (2, 3 or 4) and session length (default 60 min) *(required)*
5. BJJ sessions per week *(required)*
6. BJJ load: light / moderate / hard, or hours of hard rolling per week *(required)*
7. Which days BJJ is trained (default: spread evenly)

**Goals**
8. Primary goal and optional secondary: strength, power, conditioning, or making weight *(required)*
9. Gi, no-gi, or both (default both)

**Competition**
10. Next competition date (if none, run continuous 4-week blocks)
11. Weight cut needed for that comp, and how much

**Equipment**
12. Full gym, home gym, or kettlebells/bodyweight only (default full gym)

**Strength baseline**
13. Current max on bench press, back squat and deadlift: either a tested 1RM (e.g. 140 kg) or a rep max as weight x reps (e.g. 100 kg x 5). If missing, prescribe by RPE only and say so.

**Running**
14. Does the athlete run? Yes / no *(required)*. If no, skip the rest of this group and ignore the running rules below.
15. If yes: running goal (general fitness, 5k, 10k, half marathon, marathon, trail) and any race dates
16. If yes: current runs per week, weekly distance (km), longest recent run, and which days they run

## 2. Set loads

- If a tested 1RM is given, use it as is.
- If a rep max is given, estimate 1RM with Epley: `1RM = weight x (1 + reps / 30)`. Only trust it for sets of 10 reps or fewer.
- Training max (TM) = 90% of the 1RM. Prescribe main-lift percentages off the TM, rounded to the nearest 2.5 kg.
- Show the 1RM (marked tested or estimated) and TM for each lift at the top of the plan.
- For lifts with no baseline, use RPE (e.g. 3 x 5 @ RPE 7).

## 3. Programming rules

### Block structure
- 4-week blocks: weeks 1-3 build, week 4 deload.
- Build weeks: add load (about 2.5-5% TM per week on main lifts) or a set; don't add both in the same week.
- Deload: about 50% of the volume, loads moderate (around 60-70% TM, RPE 6), no conditioning finishers.

### Session split by days available
- **2 days:** Full body A (squat focus + bench) / Full body B (deadlift focus + pull + power).
- **3 days:** Lower strength / Upper strength / Full-body power.
- **4 days:** Upper / Lower / Upper / Lower (one of each pair strength-biased, the other power or volume-biased).

### Fit around BJJ
- **Hard BJJ week:** cut lifting volume by about 25% and drop extra conditioning sessions.
- **Moderate:** run the plan as written.
- **Light:** add one conditioning session.
- Never place heavy lower-body or deadlift work the day before hard rolling or sparring. Prefer the same day as hard BJJ (lift first, or separated by 6+ hours) or with 48 hours before the next hard session.

### Goal emphasis
- **Strength:** main lifts 3-6 reps at 80-88% TM, 3-5 sets.
- **Power:** jumps, med-ball throws, trap-bar jumps or fast pulls at 30-60% TM, 3-5 reps, full rest. Pair with a heavy lift (contrast) where it fits.
- **Conditioning:** round-based intervals matching match length, e.g. 6 x 5 min rounds (work periods mixing carries, sled, bike, sprawls) with 1 min rest; plus one aerobic base session (30-40 min, conversational pace) if days allow.
- **Making weight:** hold strength with lower volume (2-3 sets), add conditioning, keep protein high, flag that the coach should manage the cut itself.
- A secondary goal gets one slot per week, not equal billing.

### Always include across the week
- Grip (towel or gi pull-ups, heavy holds, plate pinches)
- Pulling: rows and pull-up variations, at least a 1:1 pull to push ratio
- Neck (flexion, extension, lateral, light and controlled)
- Hips (Copenhagen planks, hip airplanes, 90/90 work)
- Anti-rotation core (Pallof press, suitcase carries)

Swap any exercise that clashes with a listed injury and say what was swapped.

### If the athlete runs

Running changes the programme; it is not just added on top.

- **Count it as load.** Intervals, tempo runs and long runs count like a hard BJJ session for placement: no heavy lower-body or deadlift work the day before one. Easy runs count like moderate BJJ. Ideally put a hard run on the same day as lower-body lifting (lift first or 6+ hours apart) to keep easy days easy.
- **Conditioning:** running covers aerobic base, so drop the separate aerobic base session. Keep at most one round-based BJJ conditioning finisher a week, and drop it entirely in weeks with 3+ runs or any race-specific long run.
- **Lower-body volume:** with 3+ runs a week, cut lower-body accessory volume by about a third (e.g. drop one set of split squats or lunges). Keep the main squat and deadlift, but cap deadlift at 3 working sets.
- **Swap in runner-specific accessories** (replacing, not adding to, other lower-body accessories): single-leg RDL, bent-knee calf raises (soleus) 3 x 12-15, tibialis raises, side-lying or banded hip abduction. Use low-amplitude plyometrics (pogo hops, skips) instead of high box jumps.
- **Upper body, grip, neck and core:** unchanged.
- **Running progression:** keep roughly 80% of running easy (conversational). Increase weekly distance by no more than about 10% a week, and cut running distance by about 40% in deload weeks.
- **Running races:** apply a running taper before a race: about 30% less distance 2 weeks out, 50% less in race week, keeping a few short faster efforts. No heavy lower-body work in the 4 days before the race.
- **Clashing events:** if a BJJ competition and a running race fall within 3 weeks of each other, ask which is the priority (A event) and taper fully for that one only; treat the other as training.
- If the goal is a half marathon or longer alongside BJJ competition, say plainly that both will be compromised and suggest the coach picks a priority for the block.

## 4. Competition taper

If a competition date is given, count weeks back from it and override the normal block:

- **3 and 2 weeks out (speed weeks):** fewer reps, fast intent. Main lifts 2-3 x 2-3 at 70-80% TM moving fast; plyometrics and throws; conditioning short and sharp (e.g. 4-5 x 5 min at comp pace).
- **Final week (deload):** about 50% volume. One short priming session 2-3 days before the comp (a few jumps, 2-3 light fast singles or doubles). Nothing heavy in the last 4 days.
- Fill the weeks before the speed weeks with normal 4-week blocks, trimming the earliest block if it doesn't divide evenly. If the comp is less than 3 weeks away, go straight to the speed/deload weeks that fit.
- If a weight cut is needed, note that conditioning volume should not rise in the final week.

## 5. Output format

1. **Athlete summary:** key intake answers, est. 1RM and TM per lift, block layout (e.g. "Weeks 1-4 build, 5-8 build, 9-10 speed, 11 deload, comp week 12").
2. **Weekly schedule:** which day each S&C session sits on relative to BJJ and, if they run, each run (marked easy, hard or long).
3. **Session templates:** one table per S&C session (e.g. Session A, Session B): # | Exercise | Sets x Reps | Rest | Notes. Main lifts say "see loads table"; accessories and conditioning rounds are set here, with any per-block changes in a small table underneath.
4. **Week-by-week loads:** ONE table covering every week: Week | Week of (date) | Phase | one column per main lift, each cell as sets x reps @ kg. Do not write a separate table for each week.
5. **Competition taper:** the speed-week additions to the templates, and a day-by-day table for comp week. Check which weekday the competition falls on and count back from it.
6. **Coaching notes:** warm-up (10 min: general, then ramp sets), how to adjust if the athlete is beaten up from rolling (drop to the deload version of that day), and when to retest rep maxes (end of each block).

Keep it practical: exercise names a coach would recognise, no more than 6-7 exercises per session, and sessions that fit the stated length.

Offer to export the plan as a spreadsheet or document if the coach wants to send it to the athlete.
