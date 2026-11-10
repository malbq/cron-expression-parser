# cron-expression-parser

5-field cron expression parser:

```text
minute  hour  day-of-month  month  day-of-week
```

## Usage

```js
import { getSchedules, combine, cronRegExp, extract } from 'cron-expression-parser';

getSchedules('0 0 1 * *');
// → [{ month: 1, day: 1, hour: 0, minute: 0 }, … { month: 12, day: 1, hour: 0, minute: 0 }]
```

### Public API

| Export | Description |
| --- | --- |
| `getSchedules(expression)` | Parses the expression and returns the list of schedules |
| `combine(a, b)` | Cartesian product of components (drops invalid days in the month) |
| `cronRegExp` | RegExp for the full expression |
| `extract(match, field)` | Expands a field from the regexp match |

## What it accepts

- Numbers in ranges: minute `0-59`, hour `0-23`, day `1-31`, month `1-12`, weekday `0-6` (Sunday-Saturday)
- `*` (all), `*/n` (step), lists `a,b`, ranges `a-b`, ranges with step `a-b/n`
- When **day-of-month** and **day-of-week** are both restricted (not `*`), firing follows `crontab(5)` (Vixie/cronie): matches if **either** field matches (OR)
- Impossible calendar dates (e.g. `0 0 30 2 *`) are valid syntax and return an **empty list**

## What it rejects

- Day/month names (`MON`, `JAN`, …)
- Macros (`@daily`, `@hourly`, …)
- Extensions `L`, `W`, `#`
- Seconds field (6 fields) or year
- Weekday `7` (use `0` for Sunday)
- Leading zeros (`08`) and step `0`

Invalid expressions throw `Error` with message `Wrong pattern: …`.

## Output format

Each item is an object with the keys present in the restriction:

```js
{ minute, hour }                 // time only
{ weekday, hour, minute }        // day of week
{ month, day, hour, minute }     // calendar date
```

Examples:

```js
getSchedules('30 8 * * 1');
// → [{ weekday: 1, hour: 8, minute: 30 }]

getSchedules('0 0 15 3 *');
// → [{ month: 3, day: 15, hour: 0, minute: 0 }]

getSchedules('0 0 1 * 1');
// → [{ weekday: 1, hour: 0, minute: 0 }, { month: 1, day: 1, … }, …]
//    (OR: every Monday OR every day 1)

getSchedules('0 0 30 2 *');
// → []  // February 30 does not exist
```

## Tests

```bash
npm test
```
