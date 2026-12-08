# Zamma · LAU Course Planner

Zamma is a course and schedule planning tool built for Lebanese American University (LAU) students.

- **Live App:** [https://lauzamma.org](https://lauzamma.org)
- **Course data last updated:** shown at the top of the app (Beirut time)

## What you can do
- **Search** by course code, title, instructor, building or CRN. Use `|` to search several things at once (`psy 363|psy 322`), or put several CRNs separated by spaces (`20003 20010 20045`).
- **Filter** by instructor, start and end time, days, department and campus, or show only times that do not conflict with your classes.
- **Build several schedules** side by side, rename them, duplicate them and switch between them.
- **See the week** in a calendar with free-time gaps, an 18-credit limit tracker and time-conflict warnings.
- **Check backup sections** for any class in your schedule, including full ones.
- **Compare schedules** in the *Shared breaks* tab to see who is free when, and export it.
- **Copy your CRNs** in one tap, and **export** your schedule as PDF, JPEG or PNG.
- **Calculate your GPA and grades** in the GPA & Grade Calculator tab.
- Light and dark themes, with an optional night-mode schedule.

## About the course data
Course data comes from LAU's published class schedule and is refreshed regularly during registration. Seat counts, closed sections, instructors, rooms and times can change at any moment, so always confirm availability and prerequisites in RESIS before you register.

Found something wrong? [Report wrong course data](../../issues/new/choose). Past updates are listed in [CHANGELOG.md](CHANGELOG.md).

## Repository
This repository is the live site, served with GitHub Pages at the custom domain in `CNAME`.

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (a single self-contained page) |
| `CNAME` | Custom domain (`lauzamma.org`) |
| `favicon*`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` | Icons and install info |
| `sitemap.xml`, `robots.txt` | Search engine files |
| `404.html` | Page shown for unknown addresses |
| `CHANGELOG.md` | History of course data updates |

## بالعربي
Zamma (زاما) هو مخطط للمواد والجداول الدراسية لطلاب الجامعة اللبنانية الأميركية (LAU). ابحث عن المواد بالرمز أو الاسم أو المدرّس أو رقم الـ CRN، كوّن عدة جداول، وقارن أوقات الفراغ بينها، ثم صدّرها كصورة أو PDF. تأكد دائمًا من توفر الشعب والمتطلبات السابقة في RESIS قبل التسجيل.
