# Hi, I'm Jerry! 👋

I'm a software engineer interested in backend development, distributed systems, and computer vision. I like building automation tools and figuring out how to test them when the software they interact with changes. I enjoy building things, solving problems, and exploring new technologies. Here you'll find a mix of personal and academic projects I've worked on along the way.

## Technical skills

| Area | Technologies |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-242938?style=flat-square&logo=python&logoColor=FFD43B) ![JavaScript](https://img.shields.io/badge/JavaScript-242938?style=flat-square&logo=javascript&logoColor=F7DF1E) ![C++](https://img.shields.io/badge/C%2B%2B-242938?style=flat-square&logo=cplusplus&logoColor=75B7F2) ![C](https://img.shields.io/badge/C-242938?style=flat-square&logo=c&logoColor=A8B9CC) ![Java](https://img.shields.io/badge/Java-242938?style=flat-square&logo=openjdk&logoColor=F89820) ![C#](https://img.shields.io/badge/C%23-242938?style=flat-square&logo=dotnet&logoColor=B994FF) ![Erlang](https://img.shields.io/badge/Erlang-242938?style=flat-square&logo=erlang&logoColor=FF6584) ![Bash](https://img.shields.io/badge/Bash-242938?style=flat-square&logo=gnubash&logoColor=77CC66) |
| **Backend & APIs** | ![Node.js](https://img.shields.io/badge/Node.js-242938?style=flat-square&logo=nodedotjs&logoColor=83CD29) ![Express](https://img.shields.io/badge/Express-242938?style=flat-square&logo=express&logoColor=FFFFFF) ![REST](https://img.shields.io/badge/REST-242938?style=flat-square) ![GraphQL](https://img.shields.io/badge/GraphQL-242938?style=flat-square&logo=graphql&logoColor=FF60C9) ![gRPC](https://img.shields.io/badge/gRPC-242938?style=flat-square) ![Protocol Buffers](https://img.shields.io/badge/Protocol_Buffers-242938?style=flat-square) |
| **Frontend** | ![React](https://img.shields.io/badge/React-242938?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-242938?style=flat-square&logo=nextdotjs&logoColor=FFFFFF) |
| **Databases & caching** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-242938?style=flat-square&logo=postgresql&logoColor=80BDE8) ![Microsoft SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-242938?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-242938?style=flat-square&logo=sqlite&logoColor=77C9F5) ![MongoDB](https://img.shields.io/badge/MongoDB-242938?style=flat-square&logo=mongodb&logoColor=59C65A) ![Redis](https://img.shields.io/badge/Redis-242938?style=flat-square&logo=redis&logoColor=FF6259) |
| **Computer vision & video** | ![OpenCV](https://img.shields.io/badge/OpenCV-242938?style=flat-square&logo=opencv&logoColor=75B7F2) ![NumPy](https://img.shields.io/badge/NumPy-242938?style=flat-square&logo=numpy&logoColor=55BDE9) ![Pillow](https://img.shields.io/badge/Pillow-242938?style=flat-square) ![RapidOCR](https://img.shields.io/badge/RapidOCR-242938?style=flat-square) ![PyAV](https://img.shields.io/badge/PyAV-242938?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-242938?style=flat-square&logo=ffmpeg&logoColor=64D37B) |
| **Systems & parallelism** | ![Linux](https://img.shields.io/badge/Linux-242938?style=flat-square&logo=linux&logoColor=FCC624) ![OpenMP](https://img.shields.io/badge/OpenMP-242938?style=flat-square) ![MPI](https://img.shields.io/badge/MPI-242938?style=flat-square) ![libvirt](https://img.shields.io/badge/libvirt-242938?style=flat-square) |
| **Desktop & automation** | ![Qt (C++)](https://img.shields.io/badge/Qt_%28C%2B%2B%29-242938?style=flat-square&logo=qt&logoColor=62D876) ![Qwt](https://img.shields.io/badge/Qwt-242938?style=flat-square) ![Win32 API](https://img.shields.io/badge/Win32_API-242938?style=flat-square) ![PySide6 (Qt)](https://img.shields.io/badge/PySide6_%28Qt%29-242938?style=flat-square&logo=qt&logoColor=62D876) ![Tkinter](https://img.shields.io/badge/Tkinter-242938?style=flat-square) ![prompt_toolkit](https://img.shields.io/badge/prompt__toolkit-242938?style=flat-square) ![PyInstaller](https://img.shields.io/badge/PyInstaller-242938?style=flat-square) |
| **DevOps & cloud** | ![Docker](https://img.shields.io/badge/Docker-242938?style=flat-square&logo=docker&logoColor=39B9FF) ![Azure](https://img.shields.io/badge/Azure-242938?style=flat-square) ![Git](https://img.shields.io/badge/Git-242938?style=flat-square&logo=git&logoColor=FF6849) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-242938?style=flat-square&logo=githubactions&logoColor=59ACFF) |
| **Testing** | ![Python unittest](https://img.shields.io/badge/Python_unittest-242938?style=flat-square&logo=python&logoColor=FFD43B) ![JUnit](https://img.shields.io/badge/JUnit-242938?style=flat-square&logo=junit5&logoColor=54C985) |
| **Modeling & games** | ![NetLogo](https://img.shields.io/badge/NetLogo-242938?style=flat-square) ![Blender](https://img.shields.io/badge/Blender-242938?style=flat-square&logo=blender&logoColor=FF9B52) ![Godot](https://img.shields.io/badge/Godot-242938?style=flat-square&logo=godotengine&logoColor=77BBEF) |

## Selected projects

### [CPP Tracker](https://github.com/Jerrytd579/CPP_Tracker)

A Windows app that measures how long a rat spends in each chamber during a [conditioned place preference (CPP) experiment](https://github.com/Jerrytd579/CPP_Tracker#what-is-a-cpp-experiment).

I used [OpenCV](https://github.com/Jerrytd579/CPP_Tracker/blob/main/cpp_tracker/core.py#L103-L126) to track the center of the rat’s body in overhead video. The app calculates visit durations from [frame timestamps read by PyAV](https://github.com/Jerrytd579/CPP_Tracker/blob/main/cpp_tracker/video.py#L32-L53) so it can handle variable frame rates. Researchers can [click a visit](https://github.com/Jerrytd579/CPP_Tracker/blob/main/cpp_tracker/app.py#L774-L778) in the PySide6 interface to replay that part of the recording.

I tested the tracker on a [90-second simulation](https://github.com/Jerrytd579/CPP_Tracker/blob/main/tools/generate_demo.py) with known crossing times. It identified [all seven visits in order](https://github.com/Jerrytd579/CPP_Tracker/blob/main/VALIDATION.md#independent-synthetic-video-comparison) and timed each crossing to within one frame.

### [AA-CLI](https://github.com/Jerrytd579/AA-CLI)

A Windows app that reads the screen and automates gameplay in Anime Adventures on Roblox.

The desktop and command-line interfaces share a Python engine that uses [OCR](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/vision/field.py) and [image matching](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/vision/templates.py) to interpret the screen. After each action, the engine checks what changed. For example, the [placement logic](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/gameplay/placement.py#L703-L719) checks that the unit count increased by one before saving a tower’s position for later upgrades.

I use an [offline simulator](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/offline/simulation.py) and [session replay](https://github.com/Jerrytd579/AA-CLI/blob/main/aa_cli/storage/recording.py) to test the engine and reproduce recognition errors without launching Roblox.

### [Slashplayed Touch](https://github.com/Jerrytd579/slashplayed)

World of Warcraft running on iOS.

A version of Slashplayed with touch controls for World of Warcraft on iPhone and iPad.

I merged the touch controls from [rollarz’s Slashplayed Enhanced](https://github.com/rollarz/slashplayed-enhanced) and other contributors’ fixes into my fork of the latest version of [paulstraw’s Slashplayed](https://github.com/paulstraw/slashplayed).

### [DuckHacks Social Good](https://github.com/Jerrytd579/Duckhacks-Social-Good)

A web app that analyzes social media posts for signs of racial bias / injustice.

I [built a Python tool](https://github.com/Jerrytd579/Duckhacks-Social-Good/commit/71f56d16bf8e6d280bba7de521994b214655d28d) that used Tweepy to collect tweets for our classifier's training dataset. Our team won the Best in Education category at the 2020 DuckHacks Hackathon for Social Good.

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
