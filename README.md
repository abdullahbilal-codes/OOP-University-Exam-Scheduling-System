# University Exam Scheduling System (OOP Lab)

A Java-based desktop application developed for CS-112L Object Oriented Programming Lab. This system automates the process of scheduling university exams across multiple halls and time slots while satisfying various constraints.

## 📌 Features
- **Automated Scheduling:** Generates conflict-free timetables instantly by assigning exams to valid halls and time slots.
- **Exam Hall & Course Management:** Add and manage halls (with capacities) and courses (with student counts and durations).
- **Constraint Management:** Set preferred time slots for specific exams.
- **HTML Export:** Exports the final schedule as a beautifully colour-coded `schedule.html` file.
- **Data Persistence:** Uses Java Serialization to save and restore data (halls, exams, constraints) across sessions.
- **Robust Error Handling:** Includes custom `UnschedulableException` and input validations via GUI dialogs.

## 🛠️ Tools & Technologies
- **Language:** Java (JDK 17+)
- **GUI Framework:** Java Swing
- **IDE:** Eclipse / IntelliJ IDEA / VS Code

## 🧠 OOP Concepts Applied
- **Encapsulation:** Private fields with public getters/setters.
- **Inheritance & Polymorphism:** Abstract `Constraint` class implemented by `CapacityConstraint` and `PreferredSlotConstraint`.
- **Abstraction:** The scheduler interacts only with the `isSatisfied()` contract.
- **Method Overloading:** Demonstrated via `ExamScheduler.addConstraint()`.
- **Exception Handling:** Custom checked exceptions for explicit error management.

## 🚀 How to Run
1. Clone the repository.
2. Open the project in your Java IDE.
3. Run the `SchedulingGUI.java` file (contains the `main` method).
4. Use the GUI tabs to add halls, exams, and constraints, then click "Run Scheduler".

## 📄 Documentation
The complete project report (PDF) and presentation slides (PPTX) are available in this repository.
