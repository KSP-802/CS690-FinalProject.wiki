
# CS690 Final Project — Oliver’s Learning Tracker

---

## Assigned Scenario

### Scenario: A Day in the Life of Oliver

Oliver wants a way to:

- Track books and articles he has read
- Avoid rereading the same material unintentionally
- Organize learning resources into meaningful categories
- Log reading sessions and track time spent reading
- Set learning goals and monitor yearly progress

**Target Users:** Individual learners/readers who want to track reading habits and learning progress.

**Primary Pain Points:**

- Forgetting what has already been read
- Disorganized bookmarks and learning resources
- No visibility into reading progress or time investment
- Lack of motivation from measurable goals


## Design Navigation (Quick Links)
- [Domain Model](#domain-model-class-diagram)
- [Activity Diagrams](#activity-diagrams)
- [UI Design](#user-interface-design)
- [Architecture](#architecture)
---

## Business Requirement

**BR-01:** The system shall help learners track books and articles they consume, organize learning resources into categories, log reading sessions, and monitor yearly progress goals using a console-based application so they can avoid duplicated reading, improve organization, and feel more accomplished.

---

## Use Cases and Functional Requirements

### UC-01: Add a Book to Reading List

Goal: Allow the user to add books and track completion status.

Functional Requirements:

- [FR-01: Add a new book to the reading list](https://github.com/KSP-802/CS690-FinalProject/issues/1)
- [FR-02: Mark a book as completed with a completion date](https://github.com/KSP-802/CS690-FinalProject/issues/2)

---

### UC-02: Add an Article or Learning Resource

Goal: Allow the user to store articles or online resources instead of using messy bookmarks.

Functional Requirements:

- [FR-03: Save a learning article with title and URL](https://github.com/KSP-802/CS690-FinalProject/issues/3)
- [FR-04: View saved learning articles](https://github.com/KSP-802/CS690-FinalProject/issues/4)

---

### UC-03: Organize Items into Categories or Tags

Goal: Allow the user to organize content into learning topics.

Functional Requirements:

- [FR-05: Create and manage categories](https://github.com/KSP-802/CS690-FinalProject/issues/5)
- [FR-06: Assign categories to books and articles](https://github.com/KSP-802/CS690-FinalProject/issues/6)

---

### UC-04: Log Reading Sessions

Goal: Allow the user to track reading time and progress.

Functional Requirements:

- [FR-07: Start a reading session for a selected book](https://github.com/KSP-802/CS690-FinalProject/issues/7)
- [FR-08: End a reading session and store duration/pages read](https://github.com/KSP-802/CS690-FinalProject/issues/8)

---

### UC-05: View Progress Dashboard and Goals

Goal: Allow the user to monitor yearly reading progress and goals.

Functional Requirements:

- [FR-09: Display yearly statistics (books completed, hours read)](https://github.com/KSP-802/CS690-FinalProject/issues/9)
- [FR-10: Set and track a yearly reading goal](https://github.com/KSP-802/CS690-FinalProject/issues/10)

---

## Non-Functional Requirements

- [NFR-01: Data persistence between runs](https://github.com/KSP-802/CS690-FinalProject/issues/11)  
  This requirement is critical because Oliver’s primary problem is remembering what he has read. Without persistent storage, the system would fail its core purpose.

- [NFR-02: Input validation and clear error messaging](https://github.com/KSP-802/CS690-FinalProject/issues/12)  
  Since the application uses a console interface, validation ensures users can recover from mistakes easily and improves usability.

- [NFR-03: Usability through simple menu navigation](https://github.com/KSP-802/CS690-FinalProject/issues/13)  
  A consistent and easy navigation structure ensures users can interact with the system efficiently without confusion.

- [NFR-04: Reliability — Prevent Loss of Reading Session Data](https://github.com/KSP-802/CS690-FinalProject/issues/14)

- [NFR-05: Performance — Quick Application Load and Dashboard Response](https://github.com/KSP-802/CS690-FinalProject/issues/15)

Fast response times improve usability and encourage consistent use. Since Oliver may interact with the system frequently throughout the day, quick loading and dashboard calculations help maintain a smooth experience.


This requirement is important because session tracking is central to Oliver’s goal of measuring time spent reading. Ensuring session data is stored reliably prevents loss of progress information and maintains user confidence in the system.


---

## Constraints

- The user interface will be console-based.
- The system must be implemented using the latest version of .NET (version 10).
- The application will run locally on a user machine via command line.
- Data must persist between runs using local storage.

---

## Prototype

The prototype demonstrates the planned console interface, navigation flow, and key user interactions.

- [[Prototype Page](Prototype)](https://github.com/KSP-802/CS690-FinalProject/wiki/Prototype)

---

## Prioritization

### High Priority

- UC-01 Add Book
- UC-02 Add Article
- UC-04 Log Reading Sessions

These use cases provide the minimum viable functionality required for users to track reading behavior and gain value from the system.

### Medium Priority

- UC-03 Organize Categories

This improves usability and organization but is not strictly required for the system to function.

### Low Priority

- UC-05 Dashboard and Goals

This feature provides motivation and insight but depends on previously collected data, making it lower priority initially.

---

## Prioritization Reasoning

The prioritization is based on delivering core user value first. Features that allow users to capture and store reading information are implemented before analytical or organizational features. This ensures the application remains functional and useful even in early iterations.

---
### Domain Model (Class Diagram)
<img width="1030" height="648" alt="Domain Model" src="https://github.com/user-attachments/assets/6d56c057-2956-46ae-a514-5c9b069fb28b" />

The domain model represents the core entities of the system including books,
articles, categories, reading sessions, and yearly goals along with their relationships.

---
### Activity Diagrams

## UC01
<img width="964" height="591" alt="UC01_AddBook" src="https://github.com/user-attachments/assets/ab468303-8f0a-4843-9f5a-d173162fb324" />

## UC02
<img width="964" height="591" alt="UC02_Add Article" src="https://github.com/user-attachments/assets/4f26422e-702f-462a-afee-797d387ac6d3" />

## UC03
<img width="1056" height="770" alt="UC03 Manage Categories" src="https://github.com/user-attachments/assets/9550baa7-a88b-4ec0-aa88-5aa22b96f7d6" />

## UC04
<img width="1038" height="770" alt="UC04 Reading Session" src="https://github.com/user-attachments/assets/eddea3e3-f4a4-40d2-8a20-5615c24c18ab" />

## UC05
<img width="916" height="712" alt="UC05_Dashboard goals" src="https://github.com/user-attachments/assets/4258cded-fc3b-48e3-9c00-8e1ff4cbde79" />


---
### Architecture
<img width="2850" height="1444" alt="Architecture" src="https://github.com/user-attachments/assets/5d0ab5d6-1ea8-451e-9f90-bce25ea6e3d4" />

This architecture uses a layered design to separate responsibilities:
- The Console UI handles menus and user input.
- Services implement business logic such as validation, session rules, and stats calculations.
- A repository layer manages JSON persistence so the UI and services never directly access the file.
- Data is stored locally in a JSON file to persist between runs.

---

