# Krishi Khabar Nepal (कृषि खबर नेपाल)

A free, simple website that shows Nepali farmers which agriculture subsidies and grants are open near them.

A farmer picks a province and a district, and can filter by farmer type (crops, livestock, fish, women, youth, group or co-op). Each notice shows what it is for, how much support it gives, who can apply, the papers and steps to apply, the last date, and a link to the official government notice. Every card also warns that no one should take money to "approve" a subsidy.

The data comes from official notice pages of the federal ministry, the National Agriculture Modernization Programme, the seven provincial agriculture offices, district agriculture offices and Nepal Rastra Bank. Notices seen only in newspapers are marked "not yet confirmed" until the original is found.

Made by **Abdhesh Kushwaha**.

Krishi Khabar Nepal is independent and is not a government office. Always read the original notice before you apply.

## How it works

- `index.html` is the whole website. It has no build step and no server.
- `notices.csv` holds all the notices. To update the site, edit this one file and save it.
- The site counts down the days left from each deadline and moves a notice to "closed" by itself once the date passes.

## One row = one notice

| Column | What to write |
|---|---|
| id | Short unique code, e.g. KA07 |
| province | Koshi, Madhesh, Bagmati, Gandaki, Lumbini, Karnali, Sudurpashchim, or All (nationwide) |
| district | District name in English exactly as in the picker (e.g. Sarlahi, Eastern Rukum), or All for the whole province |
| level | federal, province, district or palika |
| for_whom | Who it is for, separated by spaces: crops, livestock, fish, women, youth, group. Leave blank if it is for everyone. Write info for data reports, so they hide when a farmer picks a type |
| title_ne / title_en | Programme name in Nepali and English |
| office | Office that issued the notice |
| kind | Call for proposals, Call for applications, Award, Loan interest subsidy... |
| support | How much: share or amount |
| who_can_apply | Who qualifies |
| papers | Documents needed, separated by a straight bar, e.g. citizenship copy\|land papers\|tax clearance. Leave blank if unknown; the checklist then says "as listed in the notice" |
| steps | How to apply, one step per bar-separated item. Leave blank to show the standard 4 steps |
| published_bs / deadline_bs | Dates in BS, e.g. 2083-09-23 |
| deadline_ad | Same deadline in AD, YYYY-MM-DD. The site counts days left from this and closes the notice by itself after it |
| status | open, closed, ongoing, announced or check |
| confirmed | yes if you read it on the office's own site; no if only seen in a newspaper or news |
| link | Link to the original notice (https only) |
| source, notes, checked_bs | Where you found it, any note, and the BS date you checked it |

Rule of thumb: never mark `confirmed` yes until you have read the original notice yourself.

Every open call, award or application gets an apply checklist (papers + steps) and the scam warning automatically. Closed notices and data reports get no checklist.
