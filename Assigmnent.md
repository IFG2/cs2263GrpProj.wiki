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