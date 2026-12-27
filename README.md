# Vertex

One app for SRM timetable, attendance and marks. 1,100+ users.

**[Open vrtex.tech](https://vrtex.tech)**

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/screens-dark.webp">
<img src="./assets/screens-light.webp" width="100%" alt="Four Vertex screens: the next class with how many you can miss, attendance by subject with the margin left, the day's timetable, and marks by subject">
</picture>
</p>

<sub>Sample data. The student is made up.</sub>

## The idea

A student portal tells you your attendance is 88.9%. What you want to know is whether you can
skip tomorrow. Vertex answers that: each subject shows the classes you can still miss before
you drop below 75%, tightest first.

<p align="center"><img src="./assets/demo.gif" width="300" alt="Walking through Vertex: home, attendance by margin, timetable, and back"></p>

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
  subgraph web["Web version, first"]
    site["App<br/>Next.js"] --> lb["Load balancer<br/>Go"] --> api["Backends<br/>Go, Fiber"]
  end
  subgraph phone["Android app, newer"]
    app["Same app<br/>Next.js, Capacitor"] --> native["Native services<br/>Java"]
  end
  api --> db[("Supabase<br/>Postgres")]
  app --> db
```

- **I wrote the load balancer.** It checks each backend's health, routes around dead ones,
  limits requests per client, and has a live console with latency percentiles per backend.
- **Then I moved the work onto the phone.** The Android app reads academic data on the device
  and uses Supabase for social features and encrypted backup.
- **One bad reply isn't a logout.** A rejected request is tried three times before the app
  signs anyone out.

## About this repo

This is the showcase; the source is private. Vertex is an independent student project, not an
official SRM app.
