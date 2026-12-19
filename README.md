# 🕎 Shabbat

A bilingual Shabbat guide and preparation checklist in a single HTML file. Find candle-lighting and Havdalah times for 18 cities, explore the 39 Melachot, and plan the week’s preparations in Ukrainian or English. No account, installation, or build step is required.

## ✨ Features

### 🕯️ Shabbat Times Calculator

- Get Friday candle-lighting and Saturday Havdalah times from [Hebcal](https://www.hebcal.com/). Both are displayed in the **selected city’s time zone**, even if your device is elsewhere.
- Choose candle lighting **18, 20, 30, or 40 minutes before sunset** and Havdalah **42, 50, 60, or 72 minutes after sunset**.
- See local estimates of Friday and Saturday sunset alongside the schedule.
- Follow a live countdown to candle lighting. At candle-lighting time, it switches to a countdown to Havdalah.
- Check the source label to see whether the times came from Hebcal, a saved response, or a local estimate. Use **Refresh** to request updated times.

### 📜 History & Meaning

Read a short introduction to Shabbat: the seventh day in Genesis, the commandment to remember Shabbat in Exodus, and the connection between rest and freedom in Deuteronomy. The guide also introduces candle lighting, Kiddush, the blessing over bread, and Havdalah.

### 📋 39 Melachot

Explore all 39 traditional categories of work, grouped by the processes they describe:

| Group | Melachot |
|---|---:|
| 🌾 From grain to bread | 11 |
| 🧵 From wool to cloth | 13 |
| 🦌 Working with hides | 7 |
| ✍️ Writing and building | 4 |
| 🔥 Fire, finishing, and carrying | 4 |
| **Total** | **39** |

Each entry includes a Hebrew term, its name in the selected language, and an expandable example. Search by Hebrew term, Ukrainian or English name, or words from an example. The glossary is an educational reference, not a practical halachic ruling.

### ✨ Shabbat Preparation

Follow a five-stage timeline: plan meals and invite guests during the week, set aside clothes on Thursday, finish shopping on Friday morning, check food and timers in the afternoon, and confirm the local candle-lighting time before Shabbat.

### ✅ Interactive Checklist

Mark off 16 preparation tasks and see the completed count and progress bar update. Checkmarks survive a reload. **Clear checkmarks** opens a native confirmation dialog and resets only the checklist—not visits or points.

### 🏆 Gamification & Rewards

| Milestone | Reward |
|---|---|
| First visit on a calendar day | 1 star and 10 points |
| Reach 7 consecutive visit days | 50 bonus points |
| Reach 30 consecutive visit days | 300 bonus points |

The **Achievements** section shows total stars, points, the current streak, the longest streak, and a 28-day visit calendar. Visits use the **device’s local date**; changing the city for Shabbat times does not change how visit days are counted.

### 🌐 Bilingual Support

Switch between 🇺🇦 **Українська** and 🇬🇧 **English**. The app remembers both your language and your selected section, so reloading the page returns you to the same tab.

## 🚀 Live Demo

**[Open the Shabbat guide →](https://shabbatjs.github.io)**

To run it locally, download the repository and open `index.html` in a modern browser. An internet connection is needed for fresh Hebcal times, but not for the glossary or checklist.

## 💾 Local Storage & Privacy

| Storage key | Contents |
|---|---|
| `shabbatPlanner.v2` | Language, selected section, city, time offsets, checklist marks, and visit dates |
| `shabbatPlanner.hebcal.v1` | Saved Hebcal event pairs for the most recently cached city, offsets, and date range |

Stars, streaks, and points are calculated from saved visit dates. If browser storage is unavailable, the planner still works, but changes last only in the open tab.

**What leaves the browser?** Schedule requests send the selected city’s preset coordinates, time zone, date range, and timing settings to Hebcal. The app does not request your device’s GPS location or include your checklist, selected tab, or visit history in those requests.

## 🛠️ Technologies

- **HTML5** — Semantic sections, expandable glossary entries, a progress bar, and a native `<dialog>`.
- **CSS** — Responsive grids, a dark theme, visible keyboard focus, and print styles.
- **Vanilla JavaScript** — No framework, package installation, or build pipeline.
- **Fetch API & AbortController** — Hebcal requests with timeouts and cancellation when settings change.
- **Intl.DateTimeFormat** — Localized dates and city-specific time zones.
- **LocalStorage API** — Saved preferences, progress, and schedule data.
- **SVG** — Embedded favicon with no separate image request.

## 📁 Project Structure

```text
shabbatjs.github.io/
├── index.html      # Application, styles, translations, and JavaScript
├── README.md       # Documentation
└── LICENSE         # MIT License
```

## 🎨 Design Features

- Dark blue background with gold accents and responsive schedule cards.
- Labeled controls, a skip-to-content link, and visible keyboard focus.
- Native disclosure controls for glossary entries and a keyboard-accessible checklist reset dialog.
- Print styles that hide navigation and controls while keeping the schedule and selected section readable.

## 📖 Usage

### Find Shabbat times

1. Choose a **City** from the list.
2. Select the candle-lighting and Havdalah offsets used by your community.
3. The schedule updates automatically; there is no Calculate button.
4. Read the source label below the countdown. If both Hebcal events are unavailable and the app shows an estimate, verify the times against your community calendar.

### Explore the 39 Melachot

1. Open **39 melachot**.
2. Browse a group or enter a search term, such as `weaving` or `אורג`.
3. Expand an entry to read its example.

### Track preparation and rewards

1. Open **Preparation** for the timeline or **Checklist** to mark individual tasks.
2. Reload the page to return to the same section with your checkmarks intact.
3. Open **Achievements** to see visit days, streaks, and points.

## 🌍 Supported Cities

| Country | Cities |
|---|---|
| 🇺🇦 Ukraine | Kyiv (Київ), Odesa (Одеса), Lviv (Львів), Kharkiv (Харків), Dnipro (Дніпро) |
| 🇮🇱 Israel | Jerusalem (Єрусалим), Tel Aviv (Тель-Авів) |
| 🇺🇸 USA | New York, Los Angeles, Chicago |
| 🇬🇧 UK | London, Manchester |
| 🇩🇪 Germany | Berlin, Munich |
| 🇫🇷 France | Paris, Marseille |
| 🇨🇦 Canada | Toronto, Montreal |

## 📚 Content Sources

- **Genesis 2:1–3**, **Exodus 20:8**, and **Deuteronomy 5:12–15** — Biblical context for Shabbat and rest.
- **Mishnah Shabbat 7:2** — Traditional enumeration underlying the 39 Melachot glossary.
- **[Hebcal Jewish Calendar](https://www.hebcal.com/)** — External provider for candle-lighting and Havdalah events.
- **[Chabad.org](https://www.chabad.org/)** — Further reading on Shabbat observance and traditions.

## 🤝 Contributing

1. Fork the repository and create a branch, such as `feature/add-city`.
2. Make your changes in `index.html`. For new interface text, include both Ukrainian and English labels.
3. Test your change in both languages. For schedule changes, check the city’s local dates, switching cities during a request, and behavior without a network connection.
4. Commit your changes, push the branch, and open a pull request.

Contributions are welcome for additional cities, translation improvements, accessibility, and holiday-specific guidance.

## 📋 Roadmap

- [x] Integrate an external provider for candle lighting and Havdalah.
- [x] Restore the selected section after a reload.
- [ ] Add Hebrew interface support.
- [ ] Add Shabbat songs and prayers.
- [ ] Add optional candle-lighting notifications.
- [ ] Support installable, offline-first PWA use.
- [ ] Display the weekly Torah portion.
- [ ] Add Shabbat recipes.

## ❓ FAQ

**How accurate are the times?**  
When available, candle-lighting and Havdalah times come from Hebcal using the selected city and offsets. The two sunset cards are always local astronomical estimates. Havdalah uses a fixed number of minutes after sunset, not an observation of nightfall. For observance, especially when Shabbat overlaps a festival, follow your community’s calendar and custom.

**Can I use the app offline?**  
Yes, if the page is already open or you have a local copy of `index.html`. The checklist, glossary, and other local features continue to work. The schedule uses a matching saved Hebcal response when available; otherwise it displays labeled estimates. The hosted app does not currently install a service worker for offline launches.

**Why did the app reopen on the Checklist instead of History?**  
It remembers the last section you selected. Choose another section and it becomes the one restored on your next visit.

**How do I reset my progress?**  
To reset tasks only, open **Checklist → Clear checkmarks** and confirm. To remove all planner data, including preferences, visits, and cached times, clear this site’s browser storage.

## 🙏 Acknowledgments

Thank you to [Hebcal](https://www.hebcal.com/) for its Jewish calendar API and to the communities and educators who preserve and teach Shabbat traditions.

## 📄 License

[MIT License](LICENSE)

---

<div align="center">

**שבת שלום | Shabbat Shalom | Шаббат Шалом**

🕯️ May your Shabbat be filled with peace and light. 🕯️

</div>
