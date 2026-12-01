# Introduction

<img width="1504" height="928" alt="image" src="https://github.com/user-attachments/assets/957544ca-f8c5-450a-96c1-3067a899b980" />


The AgentBasedProject is a desktop application simulating the development of a small community,
built as an **agent-based simulation** in Java.
Every member of the community moves around a grid and has to go through the stages of education -
from primary school, through middle school and high school, all the way to university.
On the way, agents interact with each other and with objects on the map,
which can help them advance, scare them away or send them off track.

The project was created as a group project for the Object-Oriented Programming course
at Wrocław University of Science and Technology.
The simulation is largely based on randomness, so the course and length of every run can differ greatly.

The names of the agents and objects come from Polish student slang, which gives the simulation its humorous character.

# Project structure

```
AgentBasedProject/
├── main/
│   ├── Application.java        # Entry point
│   ├── Simulation.java         # Simulation loop, rounds and end conditions
│   ├── GridMap.java            # The grid with all entities
│   ├── Entity.java             # Base class of all entities
│   ├── Active_Entity.java      # Base class of moving agents
│   ├── Static_Entity.java      # Base class of static objects
│   ├── ActiveSubclass/         # Agents: Podbus, Gimbus, Licbus, Student, Patus, Debil
│   ├── StaticSubclass/         # Objects: Gimbaza, Licbaza, Uczelnia, Piwo, Egzamin
│   ├── GUI/                    # Graphical interface (Swing)
│   ├── DataGathering/          # Running many simulations and saving the results
│   └── AppUnitTest.java        # Unit tests (JUnit)
├── Adds/                       # Class and object diagrams, test results, documentation sources
├── Dokumentacja na Projekt.pdf # Project documentation (in Polish)
└── README.txt                  # Original description of the simulation rules (in Polish)
```

# Simulation rules

### Static objects

| Object       | Meaning                | Role                                                        |
|--------------|------------------------|-------------------------------------------------------------|
| **Gimbaza**  | middle school building | turns a Podbus into a Gimbus; changes position every 5 rounds |
| **Licbaza**  | high school building   | turns a Gimbus into a Licbus                                |
| **Uczelnia** | university             | turns a Licbus into a Student                               |
| **Egzamin**  | exam                   | left behind by Licbuses; lets Patuses and Debils get back on track |
| **Piwo**     | beer                   | left behind by Patuses; attracts Students                   |

### Agents

Every agent goes through the cycle **Podbus → Gimbus → Licbus → Student**.
Each agent moves around the grid with its own speed and field of vision,
and heads towards the object it needs to advance, as soon as it sees one.

- **Podbus** (primary school pupil) - Podbuses that meet join into groups and move together.
  They get scared of older agents, and while scared they cannot advance.
- **Gimbus** (middle school pupil) - gets scared of large groups of Podbuses and of Students.
  When two Gimbuses meet, they may eliminate each other or both turn into Patuses.
- **Licbus** (high school pupil) - sometimes leaves an Egzamin behind.
- **Student** - moves randomly until it sees a Piwo, and then heads towards it.
  In every round, a Student has a small chance of becoming a Debil.
- **Patus** (troublemaker) - leaves Piwo behind as it moves.
  To get back on track, it has to reach an Egzamin, which turns it into a Licbus.
- **Debil** (a Student who went off track) - has to reach an Egzamin to become a Student again.

### End conditions

The simulation ends when:

1. a Student reaches a Piwo
2. there are no Piwos, Gimbuses, Podbuses or Patuses left on the map
3. only Patuses are left on the map and there are no Egzamins
4. there are no moving agents left
5. 600 rounds have passed

# User guide

### Requirements

To run the application, the user needs the Java Development Kit (JDK) 11 to 19.
On JDK 20 and newer the application starts, but pausing the simulation does not work.

### Running the application

The application can be compiled and launched from the root folder of the repository:

```bash
git clone https://github.com/CenturionTheMan/AgentBasedProject.git
cd AgentBasedProject
javac -d out $(find main -name "*.java" ! -name "AppUnitTest.java")
java -cp out main.Application
```

The unit tests in `AppUnitTest.java` additionally require the JUnit 4 library.

### Using the application

The main window shows the grid on the left and the settings on the right. The user can set:

- the size of the grid
- the number of each static object
- the number, speed and field of vision of each type of agent
- the time between simulation rounds

Every type of entity has its own colour, shown next to its settings.
After pressing **Inicialize Grid**, the entities are placed randomly on the grid.
The **Run Simulation** and **Pause Simulation** buttons start and stop the simulation.
Below the settings, the application shows the current round number
and the status of the simulation, including which end condition was reached.

# Authors

- Michał Dziedziak
- Karol Waszkiewicz
