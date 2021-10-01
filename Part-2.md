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