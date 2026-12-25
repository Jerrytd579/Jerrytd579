# Hi, I'm Jerry Cheng 👋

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

### [My First Game](https://github.com/Jerrytd579/My-First-Game)

I built a 2D dungeon game in Godot. I wrote [shared logic for players and enemies](https://github.com/Jerrytd579/My-First-Game/blob/master/engine/entity.gd) to handle movement, animation, and damage, then added health pickups and doors that require keys.

## Selected coursework

- **Distributed file system (C++, gRPC, Protocol Buffers)** - I implemented file transfers and asynchronous updates across clients. Per-file write locks coordinate competing writers, and checksum comparisons avoid redundant transfers.
- **Virtual machine memory scheduler (C, libvirt)** - I built a scheduler that monitors memory use across virtual machines and adjusts each guest’s allocation while keeping memory in reserve for the host.
- **Parallel computing (C, OpenMP, MPI)** - I implemented and benchmarked synchronization barriers for threads and processes, then combined both approaches to coordinate work across machines.

> Contact me for a project walkthrough or to request materials I can share under the course policies.

## Technologies

**Languages** · C, C++, C#, Java, Python, Bash  
**Web & data** · React, Node.js, Express, GraphQL, PostgreSQL, MongoDB, Redis  
**Tools & platforms** · Git, GitHub Actions, Docker, Azure, Linux, Godot
