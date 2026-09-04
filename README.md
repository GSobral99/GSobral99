# Hi, I'm Gonçalo Sobral 👋

🎓 Computer Engineering @ [ISCTE-IUL](https://www.iscte-iul.pt/) · avg 15.4/20
🏎‍🟀 Building towards a career in motorsport and automotive technology
📍 Barreiro, Portugal

📧 goncalosobral99@gmail.com · [Linkdin](https://www.linkedin.com/in/gonçalo-sobral-2b42a7313/)

---

### About me

I build projects at the intersection of software engineering, embedded systems, and machine learning - motivated by a long-standing passion for F1 and Rally. Started watching Rally events in Portugal and following F1 turned it into something I want to build a career around.

Outside of code, I'm into football, basketball, and cinema. From primary school through to high school I competed in school sports tournaments across football, basketball, athletics, handball, and gymnastics, and played korfball for the high school team.

---

### Tech

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Scala](https://img.shields.io/badge/-Scala-DC322F?style=flat-square&logo=scala&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)

![Scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![ASP.NET](https://img.shields.io/badge/-ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Projects

**[ac-lap-coach](https://github.com/GSobral99/ac_lap_coach)** · Python
Real-time telemetry lap coach for Assetto Corsa. Reads live car data directly from the game's shared memory, aligns laps by normalized track position using NumPy interpolation, auto-detects corners from AI spline curvature data via SciPy peak detection, and delivers spoken sector feedback via Windows SAPI. CI/CD pipeline via GitHub Actions (pytest + ruff).

**[arduino-can-bus-simulator](https://github.com/GSobral99/arduino-can-bus-simulator)** · C / Arduino
Physical simulation of a CAN bus network - the protocol used for ECU-to-ECU communication in road and race cars. Built with two Arduinos and MCP2515/TJA1050 controllers; demonstrates ID-based arbitration and multiplexing. Stage 2 adds real sensor input: potentiometer (RPM), LDR (temperature), and an event-driven emergency alert with three-level priority arbitration.

**[f1-strategy-predictor](https://github.com/GSobral99/f1-strategy-predictor)** · Python / Scikit-learn (in progress)
ML pipeline built on real 2024/25 F1 session data via the FastF1 API. Engineers features from tyre compound, tyre age, stint number and fuel-corrected pace, and trains a Gradient Boosting model to predict lap times - targeting the core race strategy question: given this tyre at this age, how fast will the car go, and when should it pit? PyTorch neural net comparison and multi-race generalisation in progress.

**[race-engineering-tool](https://github.com/GSobral99/race-engineering-tool)** · TypeScript / C# / ASP.NET Core (in progress)
Full-stack internal debrief tool for reviewing session data. React + Vite frontend with Recharts stint comparison charts; ASP.NET Core Minimal API backend with SQLite/Entity Framework Core. Imports CSV exports from the lap coach and strategy predictor, exposing them through a typed REST API. Frontend builds cleanly under TypeScript strict mode.

---

### Academic projects

<details>
<summary>BSc in Informatics Engineering @ ISCTE-IUL - coursework projects</summary>

| Project | Description | Stack |
|---|---|---|
| [OOPprojectFishFillets](https://github.com/GSobral99/OOPprojectFishFillets) | Object-oriented programming project | Java |
| [AIprojectConnect4](https://github.com/GSobral99/AIprojectConnect4) | AI project - Connect 4 with game-tree search (Monte Carlo and Minimax) | Python |
| [CDSI](https://github.com/GSobral99/CDSI_Project) | Information systems development | OutSystems |
| [IPprojectCheckers](https://github.com/GSobral99/IPprojectCheckers) | Imperative programming - Checkers game | Java |
| [KonaneGame---PPM](https://github.com/GSobral99/KonaneGame---PPM) | Multiparadigm programming - Konane board game | Scala, JavaFX |
| [AIpokemon](https://github.com/GSobral99/AIprojectPokemonRoute) | AI project - combines symbolic logic programming and fuzzy inference | Python, Prolog|
| [Operating-SystemsProject](https://github.com/GSobral99/Operating-SystemsProject) | Operating systems project | C, Bash |
| [DBproject](https://github.com/GSobral99/DBproject) | Database project | MySQL, PHP |
| [DAA](https://github.com/GSobral99/AlgorithmDesignAndAnalysis_Project)  | Design and analysis of algorithms | Python (Jupyter) |
</details>
