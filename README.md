# How old are open job listings?

On 23 December 2026, [HiredLane](https://hiredlane.com) read the open jobs on 143 employers' own job boards and worked out how long ago each one was published. This file lists the age of all 23,374 listings. It does not say which employer each one belongs to.

**About half were at least 54 days old. 46% were at least 60 days old, and one in three at least 90. 8% were from the last week.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ages-dark.png">
  <img src="ages-light.png" width="860" alt="Bar chart of 23,374 open jobs by days since they were published. Less than 7 days: 1,928, 8%. 7 to 29 days: 5,621, 24%. 30 to 59 days: 4,961, 21%. 60 to 89 days: 3,067, 13%. 90 to 179 days: 4,626, 20%. 180 days to a year: 2,106, 9%. A year or more: 1,065, 5%. Together, 10,864 jobs, 46%, were at least 60 days old.">
</picture>

| | All listings | Naming India | Naming the UK |
|---|--:|--:|--:|
| Open listings | 23,374 | 675 | 1,215 |
| Employers | 143 | 44 | 86 |
| Middle (median) age | 54 days | 55 days | 49 days |
| Published in the last 7 days | 1,928 (8%) | 40 (6%) | 107 (9%) |
| 60 days old or more | 10,864 (46%) | 315 (47%) | 525 (43%) |
| 90 days old or more | 7,797 (33%) | 220 (33%) | 370 (30%) |
| A year old or more | 1,065 (5%) | 31 (5%) | 77 (6%) |

The oldest was published in April 2019 and was still listed on the employer's own job board on 24 December 2026.

## The data

[`job-listing-ages-2026-12-23.csv`](job-listing-ages-2026-12-23.csv) has one row per open listing, sorted by age.

| Column | Meaning |
|---|---|
| `days_since_published` | Whole days since the job was published. 0 means less than a day |
| `salary_shown` | 1 if HiredLane could read a salary range from the listing, otherwise 0 |
| `names_india` | 1 if the location names India (see the exact words below) |
| `names_uk` | 1 if the location names the UK (see the exact words below) |

## How it was counted

- **Source:** the job boards employers run on their own hiring systems, not a job site that copies listings.
- **Age:** time from the published date in the employer's system to 23 December 2026, 23:47 India time.
- **Median:** worked out from exact times. The file rounds down to whole days, so the median you get from it is one day lower for all jobs.
- **Which systems:** Greenhouse (82% of these listings, using the date the job was first published), Ashby (18%, using its published date), and a few on Recruitee and Workable.
- **What was left out:** 1,096 jobs at 14 employers whose system gives the date a listing was created instead of the date it was published. Including them would make the ages look slightly higher, with 47% at 60 days or more instead of 46%.
- **Places:** a listing counts for India if its location includes India, IND, Bengaluru, Bangalore, Mumbai, Hyderabad, Gurugram, Gurgaon, Pune, Delhi, Chennai, Noida, Kolkata or Mohali. It counts for the UK if it includes United Kingdom, Great Britain, UK, GB, GBR, England, Scotland, Wales, London, Manchester or Edinburgh, after removing look-alikes such as New England and Manchester, New Hampshire. Listings that name only another city are missed. A listing that names several places counts in each one. If an employer lists the same role separately for several cities, each listing counts.
- **Check against the source:** on 24 December, dates for 22 randomly chosen employers (11 on Greenhouse, 11 on Ashby) were compared with their live job boards. 3,827 of 3,830 matched. Another 62 listings could not be found again, most likely because they had closed or been edited overnight.

You can check the totals yourself:

```python
import csv
rows = list(csv.DictReader(open("job-listing-ages-2026-12-23.csv")))
ages = [int(r["days_since_published"]) for r in rows]
print(len(ages), sum(a >= 60 for a in ages), sum(a < 7 for a in ages))  # 23374 10864 1928
```

## What it doesn't show

- **An old listing is not proof of a fake job.** Some roles are left open on purpose, and some are hard to fill.
- **It is not the whole job market.** These are mostly technology and other large, international employers.
- **Age is not the same as time spent open.** It runs from the published date. Greenhouse gives the day a job was first published. If the job was taken down for a while and put back up, its age can include that gap.
- **One night's count catches more long-running listings than short ones,** because jobs that open and close quickly are easy to miss.
- **It was the week before Christmas,** when fewer jobs are likely to be published than usual.
- **Some jobs are older than they look.** An employer that posts the same role again as a new listing resets its date.
- **A few employers are much bigger than the rest.** The largest has 15% of all these jobs. Without it, the share that is 60 days old or more is 47%. Leaving out the largest employer in each country gives 46% for India and 44% for the UK.
- **Salary is undercounted.** It is 1 only when the range could be read automatically, so don't use it to compare countries.

## Using it

Free to use, share and adapt with credit, under [CC BY 4.0](LICENSE). That includes the chart, in a [light](ages-light.png) and a [dark](ages-dark.png) version. Suggested credit:

> Data: HiredLane (hiredlane.com), 23,374 open listings on 143 employers' own job boards, 23 December 2026

For a question, a correction or another breakdown, [open an issue](../../issues).

HiredLane made this. It is a job search site with a free plan and a paid plan. It shows when each job was published, or when HiredLane first saw it, and gives each job a risk score that goes up with age. That score is an estimate, and it was not used in this count.
