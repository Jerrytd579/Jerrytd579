# Hi, I'm Jerry! 👋

I'm a software engineer interested in backend development, distributed systems, and computer vision. I like building automation tools and figuring out how to test them when the software they interact with changes.

## Technical skills

![Python, JavaScript, C++, C, Java, C#, Bash, React, Next.js, Node.js, Express, GraphQL, PostgreSQL, MongoDB, Redis, Git, GitHub Actions, Docker, Azure, Linux](https://skillicons.dev/icons?i=py,js,cpp,c,java,cs,bash,react,nextjs,nodejs,express,graphql,postgres,mongodb,redis,git,githubactions,docker,azure,linux&perline=10)

| Area | Technologies & skills |
| --- | --- |
| Languages | Python, JavaScript, C++, C, Java, C#, Erlang, Bash |
| Backend & APIs | Node.js, Express, REST, GraphQL, gRPC, Protocol Buffers |
| Frontend | React, Next.js |
| Databases & caching | PostgreSQL, MongoDB, Redis |
| Computer vision | NumPy, Pillow, template matching, optical character recognition (RapidOCR) |
| Systems & parallel computing | Linux, TCP sockets, concurrency, OpenMP, MPI, virtualization with libvirt |
| Desktop automation | Win32 API, Tkinter, prompt_toolkit |
| DevOps & cloud | Docker, Azure, Git, GitHub Actions |
| Testing & performance | Unit testing (Python unittest, JUnit), regression testing, offline simulation, session replay, benchmarking |
| Modeling & game development | Agent-based modeling with NetLogo, Godot |

## Selected projects

### [AA-CLI](https://github.com/Jerrytd579/AA-CLI)

A Windows app that reads the screen and automates gameplay in Anime Adventures on Roblox.

The desktop and command-line interfaces share a Python engine that uses [OCR](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/vision/field.py) and [image matching](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/vision/templates.py) to interpret the screen. After each action, the engine checks what changed. For example, the [placement logic](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/gameplay/placement.py#L703-L719) checks that the unit count increased by one before saving a tower’s position for later upgrades.

I use an [offline simulator](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/offline/simulation.py) and [session replay](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/storage/recording.py) to test the engine and reproduce recognition errors without launching Roblox.

### [Slashplayed Touch](https://github.com/Jerrytd579/slashplayed)

World of Warcraft running on iOS.

A version of Slashplayed with touch controls for World of Warcraft on iPhone and iPad.

I merged the touch controls from [rollarz’s Slashplayed Enhanced](https://github.com/rollarz/slashplayed-enhanced) and other contributors’ fixes into my fork of the latest version of [paulstraw’s Slashplayed](https://github.com/paulstraw/slashplayed).

### [DuckHacks Social Good](https://github.com/Jerrytd579/Duckhacks-Social-Good)

A web app that analyzes social media posts for signs of bias.

I [built a Python tool](https://github.com/Jerrytd579/Duckhacks-Social-Good/commit/71f56d16bf8e6d280bba7de521994b214655d28d) that used Tweepy to collect tweets for our classifier's training dataset. Our team won the Best in Education category.

### [DuckIt](https://github.com/adapap/duckhacks)

A platform where Stevens students can report campus issues, vote on priorities, and track student government responses.

Our team won first place overall at DuckHacks 2019.

## Selected coursework

### Happybox Dashboard · Senior design project

A dashboard for comparing 30-day and 60-day conversion rates across selected dates using Happybox’s Shopify order data.

On a four-person team, I contributed to the initial interface mockup, prototyped Shopify API requests, and helped connect the order processing backend to the React and Next.js dashboard.

### Systems and parallel computing

- **Distributed file system (C++, gRPC, Protocol Buffers)**  
  A file service that keeps shared files in sync across multiple clients.  
  I implemented file transfers and asynchronous updates across clients. Per-file write locks coordinate competing writers, and checksum comparisons avoid redundant transfers.

- **Virtual machine memory scheduler (C, libvirt)**  
  A scheduler that redistributes memory among virtual machines on the same host.  
  I used libvirt to monitor each guest’s memory use and adjust its allocation while keeping memory in reserve for the host.

- **Parallel computing (C, OpenMP, MPI)**  
  A set of benchmarks comparing how threads and processes wait for one another at synchronization points.  
  I implemented and benchmarked synchronization barriers for threads and processes, then combined both approaches to coordinate work across machines.

### Networking and concurrency

- **Multi-room chat server (Erlang)**  
  A chat service where users can join multiple rooms under one nickname.  
  I used message passing to coordinate separate chatroom processes. The server rejects duplicate nicknames and propagates name changes to every room a user has joined.

- **TCP chat client (C, POSIX sockets)**  
  A terminal app for sending and receiving messages over a TCP connection.  
  I co-developed the client and used `select()` to monitor keyboard input and the network socket so incoming messages appear while the user types.

### Web development and testing

- **Stevens Esports Dashboard (Node.js, Express, MongoDB)**  
  A dashboard for Stevens Esports organizers to manage team rosters and match schedules.  
  I wrote MongoDB functions to look up players and record their positions, starter status, and captain roles.

- **HeaReal (Node.js, Express, Redis, Last.fm)**  
  A social app where people can discover music, share tracks, and like posts.  
  I wrote API routes to look up tracks, albums, and artists on Last.fm and added Redis caching for repeat album and artist requests.

- **Web authentication (Node.js, Express, bcrypt)**  
  A login system that limits access to a private page to signed-in users.  
  I implemented password verification with bcrypt and session handling for login and logout.

- **Family tree validation (Python, unittest)**  
  A tool that checks family trees for inconsistent dates and relationships.  
  I contributed automated tests for GEDCOM records, including checks for marriages dated before a person’s birth.

### Agent-based modeling

- **Battle of Hastings simulation (NetLogo)**  
  An agent-based model of the Battle of Hastings that simulates the behavior of individual units.  
  My role on the team was to debug how units behaved during a feigned retreat, a maneuver intended to draw opponents out of formation.

> Contact me for a project walkthrough or to request materials I can share under the course policies.
