COOK TIME DISPLAY RULES
=======================

INPUT DATA FORMAT
- All durations are provided in minutes as a min/max object:
    durationInMins: { min: number, max: number }
- If min === max, it is a fixed duration (no range): { min: 10, max: 10 } → "10 min"
- If min !== max, it is a range: { min: 20, max: 30 } → "20-30 min"
- All conversion and formatting logic operates on these raw minute values

FORMAT
- Units: "hr" and "min" (never "hrs" or "mins", never pluralise)
- Space between number and unit: "1 hr" not "1hr"
- Space between hours and minutes: "1 hr 25 min"
- Concatenated structure: [primary time] + [passive label]  (passive value omitted)
  e.g. "30 min + rest" NOT "30 min + rest 10 min"
- Individually formatted structure: each time type on its own line with full label and value
  e.g.  Cook    30 min
        Rest    20 min

DATA PRIORITY (highest to lowest)
1. Prep + Cook combined → "1 hr 45 min"
2. Total time only → "1 hr 30 min"
3. Ready-in only → "30 min"
4. No data / passive only → do not display

CALCULATION RULES
- Input is always in whole minutes (from durationInMins.min / durationInMins.max)
- Add prep + cook min values: { min: 20 } + { min: 25 } = 45 → "45 min"
- If total minutes ≥ 60, convert to hr/min: 70 min → "1 hr 10 min"
- If total minutes ≥ 5760 (96 hr / 4 days), convert to days: 7200 min → "5 day"
- Fractional hours are a result of conversion only, not input (input is always whole minutes)
- No decimal or text fractions in output: use Unicode (½ ¼ ¾) where applicable
- "day" unit does not pluralise: "1 day", "5 day" (same rule as hr/min)

PASSIVE TIMES
Two display modes depending on intended rendering:

Concatenated (all times on a single line):
- Show passive label only, no time value: "45 min + chill" NOT "45 min + chill 30 min"
- Multiple passives appended in sequence: "1 hr + marinate + chill"

Individually formatted (each time rendered as a separate line item):
- Show full label and time value per item:
    Cook    30 min
    Rest    20 min
- Fractional days: if passive time exceeds 4 days with a remainder, use Unicode fractions: "4 ½ day", "5 ¼ day"
  Supported fractions: ½ (U+00BD), ¼ (U+00BC), ¾ (U+00BE)
  Space between number and fraction: "4 ½ day" not "4½ day"

Both modes:
- Label always lowercase: freeze, marinate, chill, rest, soak, prove, set, cool
- Passive only (no primary time) → do not display anything

TIME RANGES
- A range exists when durationInMins.min !== durationInMins.max
- Format both ends independently, then join with a hyphen (no spaces): "20-30 min"
- Each end follows the same conversion rules (min → hr/min → day)
- Ranges with passive labels: "20-30 min + rest"
- Mixed unit range example: { min: 70, max: 90 } → "1 hr 10 min-1 hr 30 min"

DO NOT DISPLAY when:
- No time data of any kind
- Passive time exists but no primary time
- Never show "0 min" or empty placeholder

SURFACES AFFECTED
- Recipe cards, recipe pages, cook mode, search results, collections
- All previously using "h"/"m" format must be updated to "hr"/"min"