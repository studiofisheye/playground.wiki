
# Sprint Planning & Estimating

## Introduction

Product Owner (PO) and backlog pruning are critical components to the overall effectiveness of sprint planning. The IT Solutions Developer manager, however, will fill that role and do those tasks, with a senior developer and UCOM as necessary. The development team will also hold a prioritization and information sharing meeting with UCOM at the beginning of each sprint to verify the sprint goals, to clarify requests and to discuss miscellaneous issues. 

This outline focuses on individual developer tasks and the web development team sprint cycle, but the goal is to establish tools that help structure sprint planning and manage the client's expectations of deliverables.

## Sprint Schedule

The web development team works in two-week sprint cycles, beginning Monday and ending on Friday of the next week. The Scrum ceremonies and other major milestones are identified in the following table.


| | Mon| Tues | Wed | Thurs | Fri |
| -------- | -------- | -------- | -------- | -------- | -------- |
| Week 1 | Daily Standup, Sprint planning, Web devs meeting with UCOM| Daily Standup | Daily Standup | Daily Standup | Daily Standup |
| Week 2 | Daily Standup | Daily Standup | Daily Standup, UAT | Daily Standup, Deploy, Sprint Pre-planning | Daily Standup, Demo/Retro |

When planning a sprint, the team should do the following task review:
- items in the previous spring that are not started 
- items in the current sprint that are still in progress
- items whose status needs to be changed to close out the following sprint

In sprint planning, the team should also account for their time in the next two weeks:
- vacation, medical appointments, vacation or volunteer hours
- more than usual number or length of meetings, or both
- group retreats or town halls

to make sure to not overbook the team with tasks



## Task Estimating

Rather than an exact measure, developers will provide an estimate for each task or sub-task. If a task is a week or more of work, represented by an 8, it should be further broken down into sub-tasks to schedule a portion of the work. Furthermore, before and during sprint planning, developers should break down user stories and tasks into the smallest meaningful piece of work possible.

Our team will estimate task time with Fibonacci numbers, which provide estimates of the time to complete a task, accounting for typical interruptions (e.g. meetings, collaboration, bathroom breaks, and etc.).

### Guidelines for estimating task size in a sprint cycle

1. Break down the task or story to the smallest meaningful piece of work possible
2. Use the time estimate scale below to assign the appropriate size to a task
3. If necessary, break up large tasks into smaller workable sub-tasks that will fit in a sprint cycle
4. As of this writing, each task is not allowed to go over a 13
5. The accumulation of tasks assigned to an individual team member in any sprint cycle is not to exceed 13 

| Fibonacci Number | Estimated time |
| ------------ | ----------- |
| 1 | Simple task |
| 2 | Couple hours |
| 3 | Full Day |
| 5 | 3 days |
| 8 | 1 week |
| 13 | 2 weeks (or more) |

If tasks are not completed within the sprint, they can be moved to the next sprint cycle; but they may need to be re-evaluated for their complexity, size, and priority. Also, additional tasks may be added to the current sprint if all tasks in the sprint have been completed and there is still sufficient time left in the sprint cycle.

**Sprint board (simplified workflow):**

| Task status | Description |
| ----------- | ----------- |
| New | Initial state of a task. It needs requirements and prioritization. |
|To Do | The task has been assigned, and if sized accurately, should to be completed by the end of the sprint. |
| In Progress | The individual(s) to which the task is assigned has moved it to In Progress and is actively working on it. |
| Blocked | The progress on the task has been impeded upon by an unforeseen circumstance, and work may not continue until the impedance has been eliminated. |
| Done | The task itself is completed by the individual to which it is currently assigned. This task is not necessarily associated with a completed deliverable or feature. |

<!--- This needs to be reworked:
The status chart above correlates to the equivalent status markers established for the default workflow for UCOM. So, when you move a task to a different status from within the simplified workflow dashboard view it will automatically reflect appropriately using UCOM's status markers on their board. -->

## Task or Story Guidelines

There are some common principles and guidelines in projects using the Agile product/project lifecycle.

### The INVEST Principle

[INVEST](https://www.agilealliance.org/glossary/invest/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'invest))~searchTerm~'~sort~false~sortDirection~'asc~page~1)) is a pneumonic to help people remember key principles when writing a story card. This pneumonic is usually used by the Product Owner role when dealing with the client or Product Steakholders:

- I - Independent
- N - Negotiable
- V - Valuable
- E - Estimable
- S - Small
- T - Testable

### The three Cs Formula

- Card (team read the card before building the feature)
- Conversation (team discuss with product owner or customer ***See Introduction***)
- Confirmation (after build team confirm with product owner that the feature meets the criteria)

### Story Description

- Template (The three Rs)

```
As a <Role>
I want/need <Requirement>
So that <Reason/ROI>
```

### Technical Stories

Technical Stories vs User Stories
- [Technical Stories - Agile Development](http://rgalen.com/agile-training-news/2013/11/10/technical-user-stories-what-when-and-how)
- [User Stories and Technical Stories](http://www.seilevel.com/requirements/user-stories-technical-stories-agile-development)
- [How to write a user story - A programmers perspective](https://medium.com/@sasa_sekulic/how-to-write-a-user-story-a-programmer-s-perspective-part-1-573f413e0bae)

## Sources

- [Agile Alliance](https://www.agilealliance.org/glossary/invest/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'invest))~searchTerm~'~sort~false~sortDirection~'asc~page~1))
- Udemy course: User Stories for Agile+Product Owner+Business Analysis
- [Agile Manifesto](http://agilemanifesto.org/)

## Resources
- [Excel template](https://creightonuniv-my.sharepoint.com/:x:/g/personal/klm88849_creighton_edu/EfiA_J7wYxtEj_fagp1IEdUBJdTl0zDX-Rfy_bmqdH6qag?e=4uyNEQ)
Template that can be used to total up each persons points. You export the sprint into csv then delete all columns except title, custom status, assigned to and size. Then copy and paste those columns/rows into the template. You likely will need to expand the range on the template to encompass all line items.