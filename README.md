# Aqua Robotics — Robot Directional Control System

**CS3338 Software Engineering | Group 7 | Fall 2026**  
Edis Aviles and Juan Cardenas II · Cal State LA

A conceptual web application for securely controlling a robot through Forward, Backward, Left, Right and Stop commands. Our design separates the user interface, authorization boundary, account database, robot controller and physical hardware, with status and error feedback returned to the operator.

**This is a documentation-based simulation, not an implemented or deployed application.**

## Project links

- [Jira project and backlog](https://calstatela-cs-3338-fall-2026.atlassian.net/jira/software/projects/AQUA/boards/68/backlog)
- [GitHub repository](https://github.com/EdisXT/CS3338-Final-Project)
- [Software Design Document](docs/SDD.tex)
- [Software Requirements Specification](docs/SRS.tex)
- [Design Specification](docs/DesignSpec.tex)
- [Workflow diagram](assets/Robot_Control_System_Workflow_Diagram.png)
- [Proposed Docker Compose](docker-compose.yml)
- [README / User Manual](docs/UserManual.tex)
- [Snapshot Objectives](docs/SnapshotObjectives.tex)
- [TestRail reports and test cases](tests/)

## Objectives

1. Snapshot 1: define scope, core architecture and team responsibilities.
2. Snapshot 2: design login, authorization, sessions and account protection.
3. Snapshot 3: design robot commands, controller and status/error handling.
4. Snapshot 4: finalize the design, safety review and future work.

## Design-review results

28 cases: 23 passed documentation review, 5 blocked. No runtime or hardware tests were performed. Snapshot 4 is split into 4A and 4B to provide four TestRail reports.

## Access

Use GitHub **Code → Download ZIP** or clone the repository:

```bash
git clone https://github.com/EdisXT/CS3338-Final-Project.git
cd CS3338-Final-Project
```

Open the LaTeX documents in the `docs/` folder. Compile them with a standard LaTeX distribution (for example, run `pdflatex` twice on each file). There is no runnable application in this project. A proposed software stack and service boundary are described in the SDD.

## Team responsibilities

- **Edis Aviles:** SDD, README/User Manual, Snapshot Objectives, all four TestRail reports.
- **Juan Cardenas II:** original SRS, original design specification material and workflow diagram.
- **Both:** Jira, GitHub, milestone revisions and final presentation.
