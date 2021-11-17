# Part 1 - Team Formation
Opened: Monday, September 27, 2021, 12:00 AM

Due: Sunday, October 3, 2021, 11:00 PM

## Part 1 - Team Meet and Greet
- It is on you all to ensure that you get together and have a face-to-face introduction meeting.
- I would suggest doing some basic introductions
    - Name
    - Where are you from
    - Interests (outside of academia)
    - etc.
- Additionally, you should probably figure out what times work best for future meetings

## Part 2 - Team Building
- The goal is to form a "Jelled Team" which works well together and will succeed in this course.
- Yet, one week is not enough time to do this, but you can put the foundation in place. Part of this will be doing things that are not directly related to your course work.
    - I can't force you to do any of this, these are merely suggestions
    - Also, I'm not here to force you to be friends, rather simply colleagues
- Suggestions:
    - If you can meet up and do something like get a meal together, go for a hike, etc.
    - If you can't meet up, start a discord server and have some interesting chats, watch a TV show or movie and comment on it
    - Figure something else out that would help you get to know each other outside of the work

## Part 3 - Organization Formation
- Your team will need to hold a meeting. At this meeting, the following will be discussed and decided upon:
    - Team Name
    - Role Selection
    - Team Meeting Schedule (need a minimum of 2 meetings scheduled per week)
    - Who will be responsible for taking notes during team meetings
    - Construction of a Team Charter (see below)
- During the same meeting or at a subsequent one, but prior to the end of Week 6, you need to:
    - Form a GitHub Organization named with your Team Name (use the Free Tier)
    - Add all team members to the organization
    - Add your instructor to the organization
    - Create your project's repository in the organization
    - Add a Wiki to your repository
    - Setup your repository to have a "docs" folder be the basis of a GitHub page for your repo. Add a basic index.md to that directory.
- In the repository Wiki you will need to add the following item
    - A page titled "**Charter**" that details your Team Charter with the following sections
        - **Project Summary**: Short summary of the project, its goals, and its objectives (from the team's perspective)
        - **Team Roles**: Using the roles noted in the lecture, list who will fill each role, also identify methods the team will use to hold each other accountable to their assigned role and responsibilities.
        - **Communication Methods**: Given that this is an online project you will need to have a plan to address the following:
            - How will the team hold meetings?
            - When and how often will the team hold meetings?
            - How will the team ensure that members take part in the meetings?
            - How will the team communicate project and design decisions amongst the team members?
            - How will the team assign tasks during the project execution?
            - How will the team resolve disputes between team members?

## Submission
- For this assignment, you will simply need to submit the URL for your Team's Organization on GitHub.

# Part 2 - Planning and Specification
Opens: Monday, October 4, 2021, 12:00 AM

Due: Sunday, October 17, 2021, 11:00 PM

## Use Cases
In this part of the project, you and your team are to work through the provided System Description on the Course Project page. Using this, you will need to identify and extract all Uses Cases for the system. You will need to write these use cases up in the tabular format presented in the book. Additionally, you will need to identify the actors by name. I expect a distinct column for each actor participating in the use case (rather than a simple generic "actions performed by the actor"). Finally, you will need to document the relationships between these use cases and other use cases and actors using a Use Case Diagram. I expect the diagram to be constructed in Lucid Charts. Finally, each Use Case will need to be identified by a unique number or identifier of some kind (needed in the next section).

Both the use cases and use case diagram should be documented on a wiki page for your group's repository on GitHub. The page should be named "System Analysis". Some suggestions for editing your wiki pages:

- Wiki pages are written in markdown, so I would suggest learning this simple language. A good description and reference can be found at: [Daring Fireball: Markdown](https://daringfireball.net/projects/markdown/)
- You should not be editing your wiki directly on the GitHub page. Just like your main repository, the wiki repo can also be cloned. I suggest doing so, as it will enable group collaboration.
- Since we are using the tabular form of Use Cases, we need to use tables in markdown. Unfortunately, tables in markdown are a pain, and thus, they should be edited with a tool. I would suggest [Markdown Tables Generator](https://www.tablesgenerator.com/markdown_tables).
- For adding images from Lucid Charts, I suggest the following:
    - Add a folder to your cloned wiki repository on your local machine called "images".
    - You can then download (as a PNG (but not a transparent one as they look really bad)) the diagrams into that images folder.
    - Once you have downloaded the image you can simply add the image following the markdown syntax for images (see Daring Fireball's page)
        - The syntax is:
          `![alt text](/path/to/img.jpg "Title")`

Once you have completed your use cases, I suggest as a team you work through the system specification and your use cases to ensure that you didn't miss anything. Once this review is complete, you can then move on to the next step.

## Acceptance Tests
The next step after writing your use case is to determine how you will know that you have successfully implemented this use case in your system. For this, we need to define the acceptance criteria (which will later be used for acceptance testing). The idea here is to work through the Use Case via an example and to consider what it means for this to be acceptable in the user's view. Towards this end we need three things:

1. A set of initial circumstances (GIVEN) - the starting condition of the use case
2. The event that occurs (WHEN) - this is the starting event of the use case
3. The expected result as per the defined behavior of the system (THEN) - this is the expected outcome of the use case
4. If you need more lines for GIVEN, WHEN, or THEN, you can also use the conjunctions AND and BUT.
   You then construct a series of these GIVEN-WHEN-THEN statements, for example:

**GIVEN**: A starting balance of $200

**WHEN**: User attempts to withdraw $20

**THEN**: Machine outputs $20 and the user's balance is updated to $180

Thus, you will need to construct several examples for each use case, including for those cases when exceptions or conditions other than the main flow of the use case can occur.

You will need to document your Acceptance Test on a separate wiki page titled "Acceptance Tests". This page should be subdivided into sections where each section corresponds to a single use case (noted by an identifier). The content of the sections should be comprised of the acceptance tests for that use case.

## Conceptual Design
The final component of this part of the project is the extraction of conceptual classes from the use cases. In this section, you will need to work through each use case you have identified and begin the work of identifying conceptual classes for the system domain. As you work through this section, I would begin thinking about design patterns that may be applicable as well. In order to document your conceptual classes, you will need to create a Class Diagram using Lucid Charts, and add this diagram to a wiki page named "Conceptual Design".

## Submission
There is nothing to submit. Everything is to be found in the Wiki at your project's repository. Assuming that you have made me a member of your organization, we should be good.

# Part 3 - Design and Initial Implementation
Opened: Monday, October 18, 2021, 12:00 AM
Due: Sunday, October 31, 2021, 11:00 PM

## Sequence Diagrams
In this part of the project, you and your team are to work through the use cases you have constructed. For each use case, you need to construct a sequence diagram using Lucid Charts. As you create the sequence diagrams, you need to add them to a new wiki page in your project wiki titled: **Design** under the heading **Sequence Diagrams**.

It is suggested that once your team has completed the sequence diagrams, you should review each to ensure that it correctly captures the use case.

## Class Diagram
Once you have completed your sequence diagrams and review, you and your team need to extract the implementation level class diagram using lucid charts. This class diagram should contain all of the classes, their attributes, and methods and the relationships to be implemented between the classes. For each attribute of each class in the diagram it is expected that the proper accessibility symbol (private, public, protected, or default) is provided and the type of the attribute is set. For attributes with a type of another class within the diagram, none will be needed if you provide a relationship between the classes. For each method of each class, it is expected that the correct accessibility modifier is shown, the return type of the method is noted (if there is one), and for each parameter both the name and type are displayed. Additionally, it is expected that if a method, attribute, or classes is abstract that this is noted correctly according to UML specification and the same applies for final and static attributes or operations. For association, aggregation, and composition relationships between classes, it is expected that on each side of the relationship a multiplicity is shown and a role name with access modifier is shown (if one is applicable). The class diagram should be shown on the **Design** page of your wiki under a heading **Implementation Class Diagram**.

Again, it is suggested that once your team has completed the implementation class diagram, you should review it to ensure that it contains all the needed classes, operations, attributes, and relationships to ensure that your system will meet the necessary requirements.

At this point, it would be wise to consider design principles and patterns that can be used to improve the design of your system as it stands. Additionally, I would suggest reviewing the required design patterns and ensure that they have been weaved into the system. As you and your team are making these considerations, you should capture notes about these design decisions, and update your design to reflect your choices. You should capture these changes and your notes in a subsection of the **Design** wiki page under the heading **Design Patterns**.

## UI Design
As a team you should think through the design of your user interface. This can be done using Balsamiq Mockups. For this pat of the design I expect the wireframe to look very close to how you believe the final UI should look. This should include the window frame and decorations (i.e., the dash, square, and x on the upper corner of the window (win and linux)), menus, buttons, and general color scheme and fonts. I would suggest following the guidance and design principles from the UI design lecture. Your design should be thorough enough so that a reviewer or user can get a full sense of the application and how it would work.

Once you have completed the UI design, add your images to the **Design** page of the wiki under the heading **UI Design**.

## Submission
Again, there is nothing to submit. Everything is to be found in the wiki for your project's repository.

# Part 4 - Implementation and Test
Opened: Monday, November 1, 2021, 12:00 AM
Due: Sunday, November 14, 2021, 11:00 PM

## Get Your Project Setup
If you haven't already done so, you need to setup your project to use the concepts we have been discussing all the way through this course, at a minimum, I would setup the following items:
- Initialize the project as a Git repo on your local machines
- Initialize the project to use GitFlow
- Initialize the project to be a Gradle Application
- After that it is then up to you to determine which tools we have explored throughout the course to use
    - You will need testing and Java
    - I would suggest using Project Lombok (to make your coding easier)
    - I would suggest using Flogger to log (rather than simple System.out.println statements)
    - I would suggest using Gson for saving your data
    - I would suggest using Guava for access to collections (as it is just a good idea)
    - I would suggest using Jacoco for evaluating your testing code coverage

## Implement and Test
At this point your designs should be ready for implementation. Here is my suggestion: rather than jumping directly into it and attempting to implement everything all at once. I would order your use cases by importance. Importance can be considered identified based on dependency between your use cases. That is, does one use case provide functionality that another needs (i.e., login is required before I can start adding lists for a user, register is needed before I can login). Thinking through this will then inform you of what should be implemented first. Once you have the order down, I would then divide the work up into a set of tasks. The basic (but not all of the tasks) for a given use case would be Implementation and Testing. I would suggest that you identify N use cases to implement and test, where N is the number of team members. Each team member creates a feature for their implementation and starts the work. This may seem daunting as you may identify a single item as the only truly independent use case to work on. Don't let that stop you, to get around this you may need to "stub" out some classes/methods so that your code will work. As each use case is developed, the stubbed out code will become real code and things will begin to work correctly. As a final note, you should be implementing your UI as part of your features, so having a good idea of your UI and how it will be composed will be something to think about. I might suggest breaking down your implementation tasks into sub-components of the Model-View-Controller architecture (see chapter 12 for more details).

The goal is to a basic working version of the program completed. This means that you have completed implementation of the following:
- All classes from your class diagram are implemented
- All sequences defined by your sequence diagrams are implemented
 -The internal functionality of the system is implemented and working
- All non-UI classes have unit tests for all methods (excluding getters/setters) with at least 80% code coverage across the entire project

As you near the end of this part of the project, you will need to be getting your project ready for release. At a glance this means that you will need to use gitflow to start a release and for this part the release will be named **v1.0.0**. As part of this release, you should review your code and update your diagrams to reflect any major changes you made (i.e., any additional methods you added (i.e., non-getter/-setter methods), any fields you added, any relationships that were missed or you did not account for. Additionally, you should update your sequence diagrams to ensure that they reflect how the code actually works. For these updates, I would suggest doing this as you go. Additionally, you should select a license and ensure that all of your source code files have the license header attached to them (watch the video on that and using the license check gradle plugin), finally, you need to document your code using the good documentation practices I discussed in lecture (also I suggest doing that as you go). If you have done all of that you should be ready for release.

**So this is a lot to get done in 3 weeks, but if you are diligent, divide up your tasks appropriately you should be able to achieve it. Don't forget about the release. If there is no release, then there is no grade!!!**

## Submission
I will grade your repo based on a tagged release with the name "v1.0.0". With that being said, I will not grade release v1.0.1 or v0.9.9 or anything else not exactly named "v1.0.0" additionally, I will check the date and time of the release. Just like with homework, I will not accept a release date greater than exactly 11:00 PM April 4, 2021. Anytime after that and it will be considered a zero. Furthermore, just because you have code in your develop or master/main branch does not mean I will look at it. **If the code was not specifically tagged with the release name "v1.0.0" it will not be reviewed.** One last note, I will be looking at the log to determine who checked code in, as I expect that every single member of the team contributes source code to the project, this will factor into your individual score on the project (this is still a computer science course after all).

# Part 5 - Release and Deploy
Opened: Monday, November 15, 2021, 12:00 AM
Due: Sunday, December 5, 2021, 11:00 PM

## Finish Your Project
This component of the project is where you finish any work that was not done in the last section. That is you need to complete the remaining features, tests, and documentation. You will also need to get the project to a state where it can be compiled and ran from outside the IDE. Once all of that is done, you need to complete another release called **v1.1.0**.

## Project Demo
Once your project is complete, or you are near the end of the semester, you need to create a demo presentation of your project. This consists of the following:

A video presentation of your project (max time is 10 minutes, minimum time is 8 minutes)
- Each team member must speak during the presentation
- You should show off the key features of your program
- For each key feature, I would show how you went from design to implementation
- In addition, I would show a demo of the feature, but I would prerecord that and include it in the presentation.
Your video presentation should be uploaded to a video sharing service (i.e., youtube or the like) and a link to it included in your submission.

## Submission
I will grade your repo based on a tagged release with the name "v1.1.0". With that being said, I will not grade release v1.0.1 or v0.9.9 or anything else not exactly named "v1.1.0" additionally, I will check the date and time of the release. Just like with homework, I will not accept a release date greater than exactly 11:00 PM April 25, 2021. Anytime after that and it will be considered a zero. Furthermore, just because you have code in your develop or master/main branch does not mean I will look at it. **If the code was not specifically tagged with the release name "v1.1.0" it will not be reviewed**. One last note, I will be looking at the log to determine who checked code in, as I expect that every single member of the team contributes source code to the project, this will factor into your individual score on the project (this is still a computer science course after all). **Additionally, don't forget to provide a link to your video presentation in the text field for this submission**.
