# Hi, I'm Jerry! 👋

Software engineer interested in backend development, distributed systems, and performance engineering.
I enjoy building things, solving problems, and exploring new technologies.
Here you'll find a mix of personal and academic projects I've worked on along the way.

## Selected projects

### [Slashplayed Touch](https://github.com/Jerrytd579/slashplayed)

I integrated touch controls from [Slashplayed Enhanced](https://github.com/rollarz/slashplayed-enhanced) into my fork of [Slashplayed](https://github.com/paulstraw/slashplayed) so players can control World of Warcraft on an iPhone or iPad.

- [Fixed a camera jump](https://github.com/Jerrytd579/slashplayed/commit/c5224737b986bcdf7659851392d45c02c394eaaa) that happened when the game recentered the cursor between touches.
- [Automated the Windows build](https://github.com/Jerrytd579/slashplayed/blob/main/.github/workflows/windows-touch.yml) with GitHub Actions to test the companion app and package a portable installer.

### [DuckHacks Social Good](https://github.com/Jerrytd579/Duckhacks-Social-Good)

For a team hackathon project on bias in social media, I [built a Python tool](https://github.com/Jerrytd579/Duckhacks-Social-Good/commit/71f56d16bf8e6d280bba7de521994b214655d28d) that used Tweepy to collect tweets for our classifier's training dataset.


## Selected coursework

### Happybox Dashboard · Senior design project

Our four-person team built a dashboard for Happybox to track conversion rates using Shopify order data. Users can select a date range and compare conversions across time intervals, such as 30 and 60 days.

I contributed to the initial interface mockup, prototyped Shopify API requests, and helped connect the order processing backend to the React and Next.js dashboard.

### Systems and parallel computing

- **Distributed file system (C++, gRPC, Protocol Buffers)** - I implemented file transfers and asynchronous updates across clients. Per-file write locks coordinate competing writers, and checksum comparisons avoid redundant transfers.
- **Virtual machine memory scheduler (C, libvirt)** - I built a scheduler that monitors memory use across virtual machines and adjusts each guest’s allocation while keeping memory in reserve for the host.
- **Parallel computing (C, OpenMP, MPI)** - I implemented and benchmarked synchronization barriers for threads and processes, then combined both approaches to coordinate work across machines.

### Networking and concurrency

- **Multi-room chat server (Erlang)** - I used message passing to coordinate separate chatroom processes. The server rejects duplicate nicknames and propagates name changes to every room a user has joined.
- **TCP chat client (C, POSIX sockets)** - I co-developed a terminal client that uses `select()` to monitor keyboard input and the network socket, so incoming messages appear while the user types.

### Web development and testing

- **Stevens Esports Dashboard (Node.js, Express, MongoDB)** - Our team built a dashboard for managing team rosters and match schedules. I wrote MongoDB functions to look up players and record their positions, starter status, and captain roles.
- **HeaReal (Node.js, Express, Redis, Last.fm)** - Our team built a social app for sharing and discovering music. I wrote API routes to look up tracks, albums, and artists on Last.fm and added Redis caching for repeat album and artist requests.
- **Web authentication (Node.js, Express, bcrypt)** - I built a login flow that checks passwords against stored hashes, restricts access to a private page, and ends the session on logout.
- **Family tree validation (Python, unittest)** - I contributed automated checks to a team project that reads GEDCOM family records. My tests flag inconsistent dates, such as a marriage recorded before a person’s birth.

### Agent-based modeling

- **Battle of Hastings simulation (NetLogo)** - I worked with a team to model the battle through the actions of individual units. I focused on debugging how units behave during a feigned retreat, a maneuver intended to draw opponents out of formation.

> Contact me for a project walkthrough or to request materials I can share under the course policies.

## Technical skills

| Area | Skills and technologies |
| --- | --- |
| Languages | Python, JavaScript, C++, C, Java, C#, Objective-C, Erlang, Bash |
| Backend & APIs | Node.js, Express, REST, GraphQL, gRPC, Protocol Buffers |
| Frontend | React, Next.js |
| Databases & caching | PostgreSQL, MongoDB, Redis |
| Systems & networking | Linux, TCP sockets, concurrent programming, OpenMP, MPI, libvirt |
| Testing & delivery | Unit testing (Python unittest, JUnit), performance benchmarking, Git, GitHub Actions, Docker, Azure |
| Modeling & game development | Agent-based modeling with NetLogo, Godot |
