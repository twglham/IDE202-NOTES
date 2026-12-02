# 1. What is Software Engineering?
Think of building a house. You don't just start stacking bricks. You plan, draw a blueprint, pick materials, build in stages, inspect, and maintain it later. Software engineering is the same idea, but for software.
Simple definition: Software engineering is the practice of designing, building, testing, and maintaining software in an organized, reliable way.
Why not just "code"?
• Coding is writing instructions. Software engineering is solving a real problem well, with a team, over time.
• Real software is big, has many users, and keeps changing. Without structure, it falls apart.
Quick memory trick: Programming = cooking a meal. Software engineering = running the whole restaurant.

# 2. What Makes Good Software?
Good software isn't just "it works." It should be:
• Correct: does what the user needs.
• Reliable: doesn't crash randomly.
• Efficient: runs fast and doesn't waste resources.
• Usable: easy for real people to understand.
• Maintainable: other developers can fix or improve it later.
• Secure: protects user data.
• Scalable: still works when 10 users become 10 million.

# 3. The Software Development Life Cycle (SDLC)
The SDLC is the journey every software project goes through, from idea to retirement.
Stage
What happens
Everyday example
1. Planning
Decide the goal, budget, time, and team
"We want an app to order food"
2. Requirements
Find out exactly what users need
Users want search, cart, payment
3. Design
Plan how the system will be structured
Sketch screens and database
4. Development
Write the actual code
Programmers build features
5. Testing
Hunt for bugs and fix them
Try ordering with wrong card
6. Deployment
Release it to real users
Publish on the app store
7. Maintenance
Fix problems, add updates
Bug fixes, new features
Key idea: It's a cycle. After release, feedback leads to new planning, and the process starts again.
4. Gathering Requirements
Requirements = what the software must do. Getting these wrong is the #1 reason projects fail.
Two types:
• Functional requirements: what the system does. Example: "User can reset password."
• Non-functional requirements: how well it does it. Example: "Page loads in under 2 seconds."
Helpful ways to collect them:
• Talking to users (interviews, surveys)
• Watching how people work now
• Writing user stories: "As a [type of user], I want [a goal] so that [a reason]."
    ◦ Example: "As a student, I want to download my notes so that I can study offline."
Tip: Always ask "why?" The real need is often different from the first request.

# 5. Software Development Methodologies
A methodology is simply the way a team chooses to organize its work.
Waterfall
• Work flows one step at a time, like a waterfall: requirements, design, build, test, release.
• You finish one stage fully before the next.
• Good for: projects where requirements are clear and won't change.
• Downside: hard to go back; mistakes found late are costly.
Agile
• Build the software in small pieces, get feedback often, and adapt.
• Values (from the Agile Manifesto): people over processes, working software over heavy documentation, collaboration over contracts, responding to change over following a rigid plan.
• Good for: projects where needs change.
Scrum (a popular Agile framework)
• Work is done in short cycles called sprints (usually 1 to 4 weeks).
• Roles:
    ◦ Product Owner: decides what is most important.
    ◦ Scrum Master: helps the team follow the process and removes blockers.
    ◦ Development Team: builds the product.
• Key events: Sprint Planning, Daily Stand-up (a quick 15-minute check-in), Sprint Review, Sprint Retrospective ("what can we do better?").
• Product Backlog: the to-do list of everything wanted in the product.
Kanban
• Uses a visual board with columns like To Do, In Progress, Done.
• Limits how much work is "in progress" so the team doesn't get overloaded.
DevOps (bonus concept)
• Developers and operations teams work together so software is built, tested, and released faster and more safely, often with automation (CI/CD).

# 6. Software Design and Architecture
Design answers: "How will we build this?"
Core ideas in plain words:
• Modularity: break a big system into small parts (like LEGO blocks).
• Abstraction: hide the messy details; show only what's needed (you drive a car without knowing the engine).
• Separation of concerns: each part does one job well.
• Reusability: write once, use many times.
Common architecture styles:
• Monolithic: everything in one big application.
• Microservices: many small services that work together.
• Client-server: a user's device (client) talks to a central computer (server).
• Layered (e.g. 3-tier): presentation (what you see), business logic (the rules), data (storage).
Handy tools: UML diagrams, flowcharts, and wireframes help you draw before you build.

# 7. Coding Best Practices
• Write clean, readable code. Others (and future you) will read it.
• Use meaningful names: totalPrice beats x.
• Add comments where the "why" isn't obvious.
• Keep functions small and focused.
• Follow your team's coding standards.
• Don't Repeat Yourself (DRY): avoid copy-pasting logic.
• Do code reviews: a teammate checks your work, and you both learn.

# 8. Version Control (Git & GitHub)
Version control is like an "undo history" for your whole project, shared with your team.
Why use it?
• Track every change and who made it.
• Go back to an older version if something breaks.
• Many people can work on the same project without overwriting each other.
Words you should know:
• Repository (repo): the project folder tracked by Git.
• Commit: a saved snapshot of your changes (with a short message).
• Branch: a separate line of work, so you can try things safely.
• Merge: combining a branch back into the main code.
• Pull request: asking teammates to review your changes before merging.
• Clone / Push / Pull: copy a repo, upload your changes, download others' changes.

# 9. Testing
Testing = checking that the software works before users find the problems.
Levels of testing (small to big):
1.  Unit testing: test one small piece (a single function).
2.  Integration testing: test how pieces work together.
3.  System testing: test the whole product.
4.  Acceptance testing (UAT): the user or client confirms it meets their needs.
Other useful terms:
• Bug: a mistake in the software. Debugging = finding and fixing it.
• Regression testing: making sure new changes didn't break old features.
• Test automation: letting tools run tests for you, again and again.
• Black-box vs white-box: testing without looking at the code vs. testing with knowledge of the code.
Mindset: A good tester isn't trying to prove the software works. They're trying to break it so it gets better.

# 10. Deployment and Maintenance
• Deployment: releasing the software so users can use it (servers, cloud, app stores).
• CI/CD: Continuous Integration (merge and test code often) plus Continuous Delivery/Deployment (release automatically and safely).
• Maintenance is a big deal. A lot of a software's total cost happens after release:
    ◦ Corrective: fix bugs
    ◦ Adaptive: adjust to new systems or laws
    ◦ Perfective: improve features and speed
    ◦ Preventive: clean up code to avoid future problems

# 11. Roles in a Software Team
• Product Manager / Owner: decides what to build and why.
• Business Analyst: turns needs into clear requirements.
• UX/UI Designer: makes it easy and pleasant to use.
• Software Developer / Engineer: writes the code.
• QA / Tester: checks quality.
• DevOps Engineer: handles build, release, and infrastructure.
• Project / Scrum Master: keeps the team on track.

# 12. Soft Skills Matter Too
Software engineering is a team sport. Employers value:
• Clear communication
• Teamwork and kindness in code reviews
• Problem-solving
• Time management
• Being open to feedback
• Curiosity and continuous learning

# 13. Ethics and Responsibility
Software affects real lives. Good engineers:
• Protect user privacy and data
• Build secure and accessible software
• Are honest about limitations and risks
• Avoid harm and bias in their systems