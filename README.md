<div align="center">

# 📍 Preprocessing Time Series Data 📍

**Turning dates stored as text into dates pandas can work with: sort them, subtract them, convert time zones, and build features from them.**

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-time%20series-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

</div>

---

## 📂 What's in this folder

```
Preprocessing Timeseries Data/
├── 4. Preprocessing Timeseries Data.ipynb   ← the notebook
├── README.md                                 ← this guide
└── Time series Data/
    ├── time_series.csv          ← dates like "25-08-2012 00:00"
    ├── time_series_2.csv        ← dates like "25 Aug 2012"
    └── data_with_timestamp.csv  ← Unix timestamps like 1345852800
```

All three files hold the **same hourly counts** (18,288 rows, from **25 Aug 2012 to 25 Sep 2014**). Only the way the date is written changes.

---

## 🗺️ Contents

1. [Text → datetime](#1--text--datetime)
2. [Reading a custom date format](#2--reading-a-custom-date-format)
3. [Time-based features](#3--time-based-features)
4. [Difference between two dates](#4--difference-between-two-dates)
5. [Time zones](#5--time-zones)
6. [Unix timestamps](#6--unix-timestamps)
7. [Selecting a single value](#7--selecting-a-single-value)
8. [Cheat sheet](#-cheat-sheet)

---

## 1 · Text → datetime

```python
import pandas as pd
import datetime

data = pd.read_csv('Time Series Data/time_series.csv')
data.dtypes            # Datetime → object  (just text!)

data.Datetime = pd.to_datetime(data.Datetime, dayfirst=True)
data.dtypes            # Datetime → datetime64
```

> 💡 **When pandas reads a CSV, every date comes in as text.**
> `"25-08-2012 00:00"` is only a string of characters until you convert it.

| As text ❌ | As datetime ✅ |
|---|---|
| Sorting can go wrong | Sorts in real time order |
| No date maths | Subtract dates to get durations |
| Can't get year, month or hour | `.dt.year`, `.dt.month`, `.dt.hour` |

⚠️ **`dayfirst=True`**: the file writes the **day first** (`25-08-2012`). Without it, pandas might read `25` as the month.

🧠 *A picture of a clock vs a real clock. Both show the time, but only the real one works.*

---

## 2 · Reading a custom date format

```python
data_2 = pd.read_csv('Time Series Data/time_series_2.csv')   # "25 Aug 2012"
data_2.Datetime = pd.to_datetime(data_2.Datetime, format="%d %b %Y ")
```

The `format` describes **exactly** how the text is written: spaces, dashes and colons included.

### Format codes (directives)

Example date: **Saturday, 25 August 2012, 14:00**

| Code | Meaning | Result | Memory trick |
|:---:|---|:---:|---|
| `%a` | Short weekday | `Sat` | **a** = **a**bbreviated |
| `%A` | Full weekday | `Saturday` | **A** = **A**ll of it |
| `%d` | Day of month | `25` | **d** = **d**ate |
| `%b` | Short month | `Aug` | **b** = **b**rief |
| `%B` | Full month | `August` | **B** = **B**ig |
| `%m` | Month number | `08` | **m** = **m**onth |
| `%y` | 2-digit year | `12` | small y = small year |
| `%Y` | 4-digit year | `2012` | Big Y = big year |
| `%H` | Hour (24h) | `14` | **H** = **H**our |

> 🔑 **Small letter = short. CAPITAL = full.**
> ⚠️ `%m` = **month**, `%M` = **Minutes**. Don't mix them up.
> "Zero-padded" means a 0 goes in front of single digits: the 5th → `05`.

The same codes also work the **other way**, turning a date into text:

```python
data.Datetime.dt.strftime('%A %d %B %Y')   # → 'Saturday 25 August 2012'
```

---

## 3 · Time-based features

Take pieces out of each date and put them in new columns, so a model can spot patterns (weekends, seasons, rush hours…).

```python
# with apply + lambda: runs one row at a time
data['day_of_week']   = data.Datetime.apply(lambda x: x.day_name())
data['month_of_date'] = data.Datetime.apply(lambda x: x.month_name())
data['year_of_date']  = data.Datetime.apply(lambda x: x.year)

# with .dt: the whole column at once (shorter and faster ✅)
data['month']       = data.Datetime.dt.month          # 8
data['month_name']  = data.Datetime.dt.month_name()   # 'August'
data['day_name']    = data.Datetime.dt.day_name()     # 'Saturday'
data['day_of_week'] = data.Datetime.dt.dayofweek      # 5  (Monday = 0 … Sunday = 6)
data['day_of_year'] = data.Datetime.dt.dayofyear      # 238
```

### 🧩 Brackets or no brackets?

| | Example | Brackets? | Why |
|---|---|:---:|---|
| **Number** | `.year` `.month` `.day` `.hour` `.dayofweek` | ❌ | Already stored inside the date (an *attribute*) |
| **Name** | `.day_name()` `.month_name()` | ✅ | Python has to work it out (a *method*) |

> 🔑 **Names need brackets `()`. Numbers don't.**
> ⚠️ There's no `year_name()`, because a year is a number: use `.year`.

### Number or name, which one?

- **Number** (`month = 8`) → for **models** and **sorting**
- **Name** (`month_name = 'August'`) → for **charts and people**
- ⚠️ Sorting by name gives **alphabetical** order (April, August, December…). Sort by the number and show the name as the label.

### `apply(lambda …)` explained

| Part | Meaning |
|---|---|
| `.apply(...)` | Run a function on **each value**, one at a time |
| `lambda x: ...` | A tiny throwaway function, where `x` is one date |
| `x.day_name()` | What to do with that date |

---

## 4 · Difference between two dates

```python
data['today'] = pd.to_datetime(datetime.date.today())

difference_of_dates    = data['today'] - data['Datetime']   # '5219 days 00:00:00'
data['day_difference'] = difference_of_dates.apply(lambda x: x.days)   # 5219
```

| Step | What happens |
|---|---|
| `datetime.date.today()` | Today's date from your computer (a plain Python date). Needs `import datetime`. |
| `pd.to_datetime(...)` | Turns it into a **pandas** date, the same type as `Datetime`, so the two can be subtracted |
| `data['today'] = ...` | **One** value → pandas copies it into **every row** (*broadcasting*) |
| `today - Datetime` | Gives a **timedelta**: how long ago each row was |
| `.days` | Keeps only the number of days |

✨ Shortcuts:
```python
data['today']          = pd.Timestamp.today().normalize()   # no import datetime needed
data['day_difference'] = (data['today'] - data['Datetime']).dt.days
```

⚠️ `today` **changes each day you run the notebook**, and so does everything worked out from it.

---

## 5 · Time zones

```python
data['asia_timezone'] = data.Datetime.dt.tz_localize('Asia/Calcutta')   # 23:00+05:30
data['utc_timezone']  = data.asia_timezone.dt.tz_convert('UTC')         # 17:30+00:00
```

| Function | Its job | Does the clock time change? |
|---|---|:---:|
| `tz_localize(X)` | "These times **are already** in zone X" → adds a label | ❌ No |
| `tz_convert(Y)` | "**Show** these times in zone Y" → translates them | ✅ Yes |

> 🔑 **Localize = where the times come FROM. Convert = where you want them to GO.**
> These functions aren't tied to Asia or UTC. Any zone can go in either one.

### 💶 The money analogy

| | Money | Time |
|---|---|---|
| Bare number | `100`. Euros? Dollars? 🤷 | `23:00`. Which country? 🤷 |
| **Localize** | Write **€** on it → **€100** (nothing exchanged yet) | **23:00 India time** (same clock time, now labelled) |
| **Convert** | Exchange at the desk → **$…** (different number, same value) | **17:30 UTC** (different clock time, same moment) |

You **can't exchange money without knowing its currency**, and you can't convert a time without localizing it first:

```
TypeError: Cannot convert tz-naive timestamps, use tz_localize to localize
```

### Which way round?

Ask two questions:
1. **Where were these times recorded?** → `tz_localize` to that zone
2. **Where do I want to see them?** → `tz_convert` to that zone

| Data | Recorded in | Code |
|---|---|---|
| `Datetime` column | India 🇮🇳 | `.tz_localize('Asia/Calcutta').tz_convert('UTC')` |
| Unix timestamps | UTC 🌍 | `.tz_localize('UTC').tz_convert('Asia/Calcutta')` |

India is **UTC + 5 h 30 min**, so 23:00 in India = 17:30 UTC.

---

## 6 · Unix timestamps

```python
data_with_unix_ts = pd.read_csv('Time Series Data/data_with_timestamp.csv')
data_with_unix_ts.timestamp = pd.to_datetime(data_with_unix_ts.timestamp, unit='s')
# 1345852800  →  2012-08-25 00:00:00
```

> 🕰️ **A Unix timestamp = the number of seconds since midnight on 1 January 1970 (UTC).**

| Unix timestamp | Readable date |
|---:|---|
| `0` | 1970-01-01 00:00:00 |
| `86400` | 1970-01-02 00:00:00 (one day later) |
| `1345852800` | 2012-08-25 00:00:00 |

### ⚠️ Choose the right `unit`

| Number looks like | Counts | Use |
|---|---|---|
| **10 digits** `1345852800` | seconds | `unit='s'` |
| **13 digits** `1345852800000` | milliseconds | `unit='ms'` |

A wrong unit gives impossible dates or an error. **Count the digits.**

The result is in **UTC** but has no zone label. To show India time:
```python
data_with_unix_ts.timestamp.dt.tz_localize('UTC').dt.tz_convert('Asia/Calcutta')
```

---

## 7 · Selecting a single value

```python
data['asia_timezone'][18287]
# Timestamp('2014-09-25 23:00:00+0530', tz='Asia/Calcutta')
```

**"From the `asia_timezone` column, give me the value in row 18287."** It's like finding a cinema seat: first the column, then the row.

Clearer ways to write it:
```python
data.loc[18287, 'asia_timezone']    # by row label
data['asia_timezone'].iloc[-1]      # by position (the last row)
```

### Dot `.` or square brackets `[ ]`?

| ✅ Works | ❌ Doesn't work | Why |
|---|---|---|
| `data.asia_timezone` | `data.asia_timezone.18287` | Names can't start with a number |
| `data.month_name` | `data.month name` | Names can't contain spaces |
| `data['utc-timezone']` | `data.utc-timezone` | `-` is read as minus |

> 🔑 **Dot for simple names. Square brackets for numbers, spaces and symbols.**
> If you're unsure, use `[ ]`. It always works.

---

## 📝 Cheat sheet

```python
# ── convert ───────────────────────────────────────────
pd.to_datetime(col)                         # text → datetime
pd.to_datetime(col, dayfirst=True)          # "25-08-2012"
pd.to_datetime(col, format='%d %b %Y')      # "25 Aug 2012"
pd.to_datetime(col, unit='s')               # Unix seconds (unit='ms' for milliseconds)

# ── features (number → no brackets, name → brackets) ─
col.dt.year   col.dt.month   col.dt.day   col.dt.hour
col.dt.dayofweek   col.dt.dayofyear
col.dt.day_name()  col.dt.month_name()

# ── date maths ────────────────────────────────────────
(date_a - date_b).dt.days                   # days between dates

# ── time zones ────────────────────────────────────────
col.dt.tz_localize('Asia/Calcutta')         # label  (FROM)
col.dt.tz_convert('UTC')                    # change (TO)

# ── date → text ──────────────────────────────────────
col.dt.strftime('%A %d %B %Y')              # 'Saturday 25 August 2012'
```

### 🧠 Rules to remember

| # | Rule |
|:-:|---|
| 1 | CSV dates come in as **text**. Always `pd.to_datetime` first. |
| 2 | `.dt` = date tools for the **whole column at once**. |
| 3 | **Names need `()`, numbers don't.** |
| 4 | Format codes: **small letter = short, CAPITAL = full**. `%m` month, `%M` minutes. |
| 5 | **Localize** = write the currency on the note. **Convert** = exchange it. |
| 6 | Unix time = seconds since 1 Jan 1970. **10 digits → `'s'`, 13 → `'ms'`.** |
| 7 | Dot for names, **brackets for everything else**. |

---

<div align="center">

📚 More format codes: [Python `datetime` documentation](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)

</div>
