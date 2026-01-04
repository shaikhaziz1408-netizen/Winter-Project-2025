This project, titled **Simple Minds**, is a Java-based desktop quiz application developed using the Swing framework. 
It features a user login system, a set of rules, a timed quiz with multiple-choice questions, a 50-50 lifeline, 
and a final score summary.

Simple Minds - Quiz Application
Simple Minds is a GUI-based Java application that allows users to test their knowledge of Java programming 
through an interactive quiz interface.

**Features**
User Authentication: Users can enter their name to begin the session.

Interactive UI: Built using Java Swing and AWT for a smooth desktop experience.

Timed Questions: Each question has a 15-second countdown timer.

Lifeline: Includes a "50-50 Lifeline" that eliminates two incorrect options.

Automatic Submission: The quiz automatically proceeds to the next question or submits if the timer runs out.

Score Tracking: Tracks correct answers (10 points each) and displays a final summary.

**Project Structure**
The source code is organized into the quiz.application package:

Login.java: The entry point where users enter their name.

Rules.java: Displays the instructions and guidelines for the quiz.

Quiz.java: The core logic, containing 10 Java-related questions, timer management, and lifeline logic.

Score.java: Calculates and displays the final score with an option to play again.

icons/: Contains graphical assets used in the interface (login.jpeg, quiz.jpg, score.png).

**Technologies Used**
Language: Java 17

Framework: Java Swing (for GUI)

Build Tool: Apache Ant

IDE: Intellij

How to Run
Prerequisites: Ensure you have JDK 17 or higher installed on your system.

Compilation:

Open the project in Intellij or use the provided build.xml with Ant to compile the source files.

Execution:

Run the Login.java file to start the application.

Alternatively, run the generated JAR file located in the dist/ directory:

Bash

java -jar dist/Quiz_Application.jar
(Note: The main class is set to quiz.application.Login or specified in the manifest).

**Quiz Rules**
Answer point-to-point; all questions are compulsory.

Each question provides four options.

You have 15 seconds per question.

The 50-50 lifeline can be used only once to remove two wrong answers.