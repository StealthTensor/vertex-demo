# Vertex

**An app for SRM students that answers one question: how many classes can I still miss? Timetable, marks and attendance in one place. 1,100+ users.**

I have built and run it since November 2025. **[Open vrtex.tech](https://vrtex.tech)**

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/screens-dark.webp">
<img src="./assets/screens-light.webp" width="100%" alt="Four Vertex screens: the next class with how many you can miss, attendance by subject with the margin left, the day's timetable, and marks by subject">
</picture>
</p>

<sub>The real app with sample data. The student is made up.</sub>

## The idea

A student portal tells you your attendance is 88.9%. What you want to know is whether you can
skip tomorrow. With 40 of 45 classes attended you can miss 8 more before you drop below 75%.
With 8 of 9, the same percentage, you can miss 1. So Vertex shows the number of classes, and
puts the subject with the least room at the top.

<p align="center"><img src="./assets/demo.gif" width="300" alt="Walking through Vertex: home, attendance by margin, timetable, and back"></p>
<p align="center"><sub>Sample data again. Loading screens are cut out.</sub></p>

## What's inside

| | |
|---|---|
| **Home** | The next class, its room, and how many you can afford to miss |
| **Attendance** | Subjects sorted by margin, with history and a planner for time away |
| **Timetable** | Follows the day order, not the weekday |
| **Marks** | Every test by subject, plus a grade calculator |
| **The rest** | Calendar, mess menu, study material, friends |

## How it's built

```mermaid
flowchart LR
  subgraph web["First version: a website and servers"]
    site["App<br/>Next.js"] --> lb["My load balancer<br/>Go"] --> api["Backends<br/>Go, Fiber"]
  end
  subgraph phone["Now, on Android: on the phone itself"]
    app["Same screens<br/>Next.js, Capacitor"] --> native["Work on the phone<br/>Java"]
  end
  api --> db[("Supabase<br/>Postgres")]
  app -- "friends, backup" --> db
```

- **First I wrote a load balancer.** It stood in front of the Go backends, checked which ones were
  healthy, sent requests around the dead ones, limited how much one client could ask for, and
  had a live console.
- **Then I moved the work onto the phone.** The Android app reads a student's own data on the
  device, opens without internet, and rings class reminders from the timetable it already has.
  The servers keep the social features and an encrypted backup.
- **One number, one formula.** The home screen once said 90.1% and the attendance screen 87.0%,
  from the same data at the same moment. One took the average of the subjects, the other
  counted all classes. Now both call the same function.
- **Old numbers say they are old.** If a refresh fails, the app keeps the last good numbers and
  marks them, instead of showing an empty screen.

## About this repo

This is the showcase; the source is private. Vertex is an independent student project, not an
official SRM app. The numbers come from the college's own records and can be late there.
