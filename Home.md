Welcome to the CS690-FinalProject wiki

# Assigned Scenario

****A Day in the Life of Sophia****

Morning

Sophia sips her morning coffee and opens her sketchbook to start a new drawing. Halfway through, she flips back to an older page and notices an unfinished sketch. “I forgot about this one,” she thinks. “I should track what I’ve started and what’s still pending.”

Late Morning

During a brainstorming session at work, Sophia jots down a few new ideas for her personal blog. By the end of the meeting, the ideas are scattered across sticky notes and a random notebook page. “I’ll lose track of these if I don’t organize them soon,” she mutters.

Lunch

At lunch, Sophia talks to her friend, who’s also a writer. “I use a system to organize my projects,” her friend says. “It helps me prioritize which ones to work on.” Sophia likes the idea but isn’t sure how to apply it to her mix of creative hobbies.

Afternoon

Sophia spends the afternoon working on a short story draft. As she saves the document, she notices several unfinished drafts in her folder. “Which one was I planning to edit next?” sh ewonders, realizing she doesn’t have a clear way to manage her creative projects.

Evening

As she winds down for the day, Sophia reflects on her creative goals: finish her drawings, complete her short story, and plan her next blog post. “If I had a way to track my projects and progress, I could focus better and actually finish them,” she thinks.

## Business Requirement

We create a software allowing creatives to organize, prioritize, and track diverse projects in one place, improving focus and increasing project completion.

## Use Cases
* UC1: Track the incomplete/complete status of each project
  * [FR1: A user shall change project status between not started, in progress, and complete](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/1)
  * [FR2: A user shall view the status of each project](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/2)

* UC2: Capture and store creative ideas and projects
  * [FR3: A user shall create new ideas and projects](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/3)
  * [FR4: A user shall update or delete stored ideas and projects](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/4)

* UC3: Organize projects by type
  * [FR5: A user shall categorize projects by type](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/5)
  * [FR6: The system shall assign a 'Not Categorized' label to any project not assigned a category](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/6)

* UC4: Prioritize projects based on importance and deadlines
  * [FR7: A user shall assign priority labels](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/7)
  * [FR8: A user shall add and update deadlines](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/8)

* UC5: Review overall progress on all projects
  * [FR9: A user shall view a project progress dashboard](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/9)
  * [FR10: A user shall filter or sort dashboard by deadline or priority](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/10)

* Non-functional Requirement
 * [USE-1: A trained user shall be able to complete a core tasks (creating, updating, or deleting a project) within 2 minutes without assistance.](https://github.com/whimsicalpretzel/CS690-FinalProject/issues/11)

## Constraints
* The UI will be console-based
* The lastest version of dotnet (currently .NET 10.0) must be used

## Prototype

Prototype diagram can be found [here](https://github.com/whimsicalpretzel/CS690-FinalProject/wiki/Prototype).

## Prioritization

* Use Cases:

  * Use Case 1: High priority - Sophia expressed frustration multiple times about not knowing the progress of her projects.

  * Use Case 2: High priority - Sophia's current system has her creative work and ideas spread everywhere. Being able to have work from all of her creative endeavors is the first step toward being able to organize like her friend.

  * Use Case 3: Low Priority - Sophia wants to have an organizational system in place to help structure her work. Having everything in one system will already be an improvement over her current system, and address many of her current issues, which makes this a lower priority use case.

  * Use Case 4: High Priority - Sophia struggles with not knowing what to work on next. Prioritization gives her guidance on where to put focus her creative energy.

  * Use Case 5: Medium Priority - Being able to review the progress of her progress is one of the primary purposes of the system. With core functionality, Sophia will be able to track her progress by looking at each individual project. Later, addding the dashboard will give her the opportunity to review her progress on all goals at a glance, and filtering and sorting will allow her to focus on specfic priorities and deadlines.

* Non-Functional Requirement: Priority - High
  * Sophia has a system in place that she uses for her sketches, blog ideas, and short stories. It is an inefficient system that Sophia feels holds her back, but it is a system. Usability is of the utmost importance because a system that is difficult for her to use will have all of the same issues with her current system with increased frustration feeling like she wasted her time on the new system.

* High Priority Functional Requirements:

  * FR1 and FR2: Sophia states that she wants to be able to track her projects and progress. By giving her the ability to set, change, and see the status of each project, she will have the ability to know if a project has more work to be done.

  * FR3: Much of Sophia's frustration in her current system comes from having things in multiple different locations: sketch books, notebooks, sticky notes, and more. Providing a single place for Sophia to have much of her work saved alleviates that issue.

  * FR7: Sophia stated that she has a hard time deciding what to work on next. Priority labels provide her a map that she can follow when deciding what project needs her attention the most.

  * FR9: Sophia believes that she would be more efficient with her work if she knew the progress of her projects. A dashboard allows her to see all of her projects on a single page. At a quick glance she will have the ability to reflect on the progress of her goals, view what to work on next, and celebrate what she has accomplished.

* Medium Priority Functional Requirements:

  * FR4: It is most important that Sophia be able to add projects to her list, but as she uses the system more, she will likely want to update aspects of her project or delete projects from her list entirely as her creative focus shifts.

  * FR5: Sophia has a variety of creative endeavors, so being able to categorize each type of endeavor can help her organize all of them, but the initial ability to add projects is more important than the ability to organize them.

  * FR8: Prioritization will help guide Sophia toward what to work on next, which is a pain point in her current system; however, sometimes deadlines can also impact what work needs to be addressed. The due date can act as a secondary guide when Sophia wants to know what to work on next.

  * FR10: The ability to sort and filter the dashboard will help Sophia decide what her next work should be. This is something that will not be needed until Sophia has used the system more and has added a lot of projects. Until then, she will be able to scroll her project list to look at priority and deadlines.

* Low Priority Functional Requirements:

  * FR6: A default of 'not categorized' will allow Sophia to quickly add ideas or projects that she does not want to or care to place into a category.  However, this is not a necessary part of the system's initial functionality.