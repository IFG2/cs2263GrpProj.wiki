# Project Overview
Your team has been tasked with the development of a digital version of the board game Acquire. From boardgamegeek.com, "In Acquire, each player strategically invests in businesses, trying to retain a majority of stock. As the businesses grow with tile placements, they also start merging, giving the majority stockholders of the acquired business sizable bonuses, which can then be used to reinvest into other chains. All of the investors in the acquired company can then cash in their stocks for current value or trade them 2-for-1 for shares of the newer larger business. The game is a race to acquire the greatest wealth."

You can find the official rules for the game [here](https://www.ultraboardgames.com/acquire/game-rules.php).

I suggest studying these rules as they are the basis for your requirements.

## Minimum Viable Product
The following is the Minimum Viable Product for a game of Acquire

- At least two people can play the game.
- A game must be able to be saved to a file and loaded from a file at runtime.
- The game must correctly process a player's turn.
- The game must correctly handle merges.
- The game must correctly handle stocks and banking.
- Most game logic must be implemented.
- Must have a GUI
- The underlying system must have at a minimum 3 separate instances of design patterns (each of a different type) as discussed within the class.

## Project Breakdown
This project will be broken down into 6 parts:
- [Part 1 - Team Formation](https://github.com/IFG2/cs2263GrpProj/wiki/Part-1---Team-Formation)
- [Part 2 - Planning and Specification](https://github.com/IFG2/cs2263GrpProj/wiki/Part-2---Planning-and-Specification)
- Part 3 - Design and Initial Implementation
- Part 4 - Implementation and Test
- Part 5 - Release and Deploy
- Part 6 - Project Presentation

In order to succeed your must work together, as it is highly unlikely that a single student would be able to complete this project alone in a single semester. The layout of this project is designed to have you follow the general process laid out in the course. We first analyze the problem definition/system description, using this analysis we formulate a number of use cases or user stories. We then analyze these specifications to form the initial conceptual classes and sequence diagrams representing the system structure and behavior, respectively. Using these initial designs we can further flesh out the system design to prepare it for implementation. In addition to structure and behavior, we need to also begin considering how the system UI will be designed. Once all of the designs have been fully fleshed out we can begin the implementation phase. As we implement classes, we can update errors in our design. Furthermore, we also want to implement Unit Tests to ensure that our code is working as expected. Finally, once the system is coded and we have verified it works (through testing) we can return to the specification and ensure that we have met the requirements. At this point, we then prepare a release (including documentation updates and creation) and get the system ready for deployment.

Please review the following system description, noted design patterns, and required tools sections to understand some of what will be required of your team. Further detail of each section of this project can be found in the appropriate assignment description.

## Project Deliverables
The project is composed of four iterations, each two weeks long. At the start of each iteration, teams should conduct a quick planning meeting to figure out how to address the requirements of the iteration, and achieve the iteration's goals. The goals of the iteration will be defined by an iteration requirements page which will become available on the Friday prior to the start of that iteration. This will allow the team enough time to plan for that iteration, and if between two iterations, to take into account the results of the prior iteration's retrospective.

At the end of each iteration, the team will get together, and conduct a team retrospective and next iteration planning meeting. Here issues with the process, team members, etc. will be worked out and a plan for the next iteration generated.

In general, each iteration works as follows.

1. On the Friday, prior to an iteration, the team should meet. The purpose of this meeting is the following:
    - Discuss what went well and what did not go well in the current iteration, if in one. That is conduct a retrospective of the current iteration.
    - Verify that the current iteration's goals have been met.
    - Plan for the next iteration, if there is one.
2. Throughout the iteration, each team member works on the remaining tasks of the project, for that iteration. As you are working on a task, keep track of the time it takes to complete, and update this information on the project board. This will allow for better estimations later. As you complete tasks move them about the board.
3. When you complete a task, go and get the next one and continue the process.
4. At the end of the iteration, go back to 1.

## Required Tools
The following is a list of tools that will be needed in order to implement your system, and which will be utilized throughout this project.
A Good Java IDE
- Java - as the implementation language (JDK 16+)
- GitHub - for project managment
- Git - for source code managmenet
- GitFlow - for repository management
- Gradle - for build and dependency management
- JavaFX - for implementing your UI
- Gson - for JSON data serialization
- Checkstyle - to check your project's code style
- Travis CI - to automate building in a fresh environment
- JUnit or Spock - for unit testing
- LucidCharts - for designing your system
- GitHub Wiki - for project design documentation
- GitHub Pages - for the project page/and code documentation

## Optional Tools
The following is a list of tools that may prove useful during the course of your project, but you are not required to use them:\
- Project Lombok - to reduce the boilerplate overhead of Java
- PMD - to check for coding issues
- Spotbugs - to check for coding issues
- Any other libraries that make your development easier