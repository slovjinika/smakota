# Smakota

**Smakota** (Ukrainian: *Смакота*, "deliciousness") is a free, single-file web app for Ukrainian cuisine. It recommends what to eat each day, tracks what you actually ate, counts calories and shows reports, favorites and seasonal forecasts. Everything runs in your browser.

## Features

- **Daily recommendation:** one starter, one main course and one drink or dessert, with a short note on why each was picked (favorite, never eaten, not eaten lately).
- **Smart pick:** a recommendation algorithm that learns from your history (see below). A separate **Roulette** button gives a purely random pick that ignores history.
- **Food diary:** mark what you ate for **today and yesterday** only. Add any dish from the list, add several portions of the same dish, or create your own dish on the spot.
- **Dish catalog:** about 60 Ukrainian dishes in three groups (starter, main, drink/dessert) with calories per portion. Mark dishes as ⭐ favorite or 🚫 disliked. In **Edit list** mode you can rename, recategorize, re-calorie or delete any dish and restore deleted ones.
- **Modes:** weight loss, balanced and mass gain. They unlock after you enter gender, height and weight. The mode changes the daily calorie target and the picks.
- **Weight check:** shows how many kilograms below or above the healthy BMI range (18.5–24.9) you are.
- **Reports:** monthly report with calories per day, top dishes of the month, all-time favorites and a weight progress chart.
- **Seasonal forecast:** what you are likely to eat this season and the next, based on what you ate in the same season before.
- **Month-end reminders:** on the last day of each month, cards on the home screen ask you to enter your current weight and to download a backup. They stay until you do it. The weight is saved to your profile and to the progress statistics.
- **Languages:** Ukrainian and English. Detected automatically from the browser and can be changed in Settings.
- **Themes:** light or dark is detected automatically from the system. The dark theme uses the [Dracula](https://github.com/dracula/dracula-theme) palette. In Settings you can also pick one of five light themes: Viburnum (default), Cornflower, Sunflower, Mint and Lavender.
- **Import / export:** one JSON file with everything (history, weight, preferences, custom dishes, settings).

## Quick start

You can also just open `index.html` locally in a browser.

## How the smart pick works

For every course the app scores each dish that is not disliked, then takes the best one:

| Signal | Effect |
| --- | --- |
| Eaten recently (last 14 days, fresher counts more) | Strong penalty |
| Similar dishes eaten recently (same base, such as varenyky or potatoes) | Penalty |
| Not eaten in the last 14 days | Bonus for novelty |
| Eaten in the same season of earlier years | Bonus |
| Your ⭐ favorites | Bonus |
| Average calories of the last 7 days vs. your target | Nudges toward richer or lighter dishes |
| Mode (weight loss or mass gain) | Nudges toward lighter or richer dishes |
| Small random factor | Keeps the menu from repeating |

The **Smart tips** card on the home screen summarizes your last 7 days.

## Calories and modes

The daily target is approximate. It uses the Mifflin–St Jeor formula with a moderate activity factor (1.4) and an assumed age of 30. Weight loss uses 80% of that value and mass gain uses 115%. The app is not medical advice.

## Data and privacy

- All data is stored in your browser's **`localStorage`** (about 5 MB, enough for years of history). It is never sent with requests and never leaves your device.
- If `localStorage` is unavailable or full, the app falls back to **cookies** (split into `ukr_0`, `ukr_1`, and so on, with `ukr_n` holding the count).
- Earlier versions kept data in cookies. It is migrated to `localStorage` automatically on the first visit and the cookies are removed.
- Storage is shared by every page on the same origin (`slovjinika.github.io`), and all keys are prefixed with `ukr_`. Clearing site data erases it, so keep a backup. The app reminds you at the end of each month.

- **⚠️ Maximum local privacy:** The file makes no network requests on its own, though `<head>` includes SEO metadata pointing to the hosted URL (`canonical`, `og:url`, and `schema.org` JSON-LD). For strict offline isolation, download `index.html`, remove those metadata tags, and open the file locally via `file://`.


## Backup, restore and history import

- **Export:** Settings → *History and data* → Export downloads `smakota-YYYY-MM-DD.json` and shows the same JSON in the text box.
- **Import:** pick a file or paste JSON into the text box and press Import. Imported history is **merged** with existing history, and weight entries are merged by date. Other fields in the file replace the current ones.
- **`history-import.json`** is a ready-made example that contains eating history from 2026-11-13 to 2026-12-07.

Minimal file format:

```json
{
  "log": { "2026-12-07": ["n4", "n2", "n17"] },
  "wt": [["2026-12-07", 72.5]]
}
```

Each day maps to a list of dish IDs. The same ID twice means two portions. Built-in dishes use IDs `1`–`39` and `n1`–`n21`, and custom dishes use `c1`, `c2` and so on. Other keys in an export are `p` (profile), `m` (mode), `pri` and `dis` (favorite and disliked dish IDs), `cus` (custom dishes), `hid` and `ov` (deleted and edited built-in dishes), `lang` and `th` (language and theme).

## Customizing the dish list

Built-in dishes are defined near the top of the script in the `RAW` and `NEW` constants in the format `Ukrainian name/English name:kcal`. Only **append** new dishes at the end of a group. IDs are assigned by position, so reordering would break existing user data.


## Limitations

- Calorie values are approximate per-portion estimates.
- The diary accepts entries only for today and yesterday. Older history can be added through import.
- **🚨 Recommendations are suggestions only.** If you have a medical condition or special dietary needs, consult a specialist.

## Disclaimer

Dish recommendations, calorie values, the daily calorie target and the body-weight (BMI) estimate are for information only. They are approximate and do not replace advice from a doctor or dietitian. The author is not liable for any consequences of using these recommendations. The software is provided "as is", without warranty of any kind. Use it at your own risk. The same notice is shown in the app under Settings → About.

## License

Released under the [MIT License](LICENSE). 
