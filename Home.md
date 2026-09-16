<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EECS 581 — Project 1: Minesweeper</h1>
<p>Team wiki for the Minesweeper puzzle game built for <strong>EECS 581: Software Engineering II</strong> (Fall 2026), Professor Hossein Saiedian.</p>
<p>This wiki tracks our decisions, meeting notes, and project logistics. See the sections below for how we communicate, when we meet, and what we're building with.</p>
<hr>
<h2>Project Overview</h2>
<p>A single-player Minesweeper game on a 10x10 grid. Players uncover cells to reveal numbers indicating adjacent mines, flag suspected mine locations, and try to clear the board without detonating a mine. Mine count is user-specified (10–20).</p>
<p>Full requirements are in the <a href="https://canvas.ku.edu/courses/201692/assignments/1454714">assignment brief</a> on Canvas.</p>
<hr>
<h2>Team</h2>

Name | Role | Contact email
-- | -- | --
Will Godderz | Project Manager | wgodderz@yahoo.com
Jaydee Brown | Frontend Developer | jaydee.brown0504@gmail.com
Lea Syed | Quality Testing (UI & Input) | l680s429@ku.edu
Aidan Bergeman | Version Control & Code Quality | aidanbergeman@gmail.com
Zackary Rhodes | Backend Developer | zackary.rhodes@icloud.com
Ethan Gao | Backend Developer | e784g298@home.ku.edu
Didier Carrillo | Technical Lead | didiercarrillo40@ku.edu


<hr>
<h2>Technology Stack</h2>
<ul>
<li><strong>Language:</strong> C++</li>
<li><strong>Front end / GUI:</strong> Qt</li>
</ul>
<hr>
<h2>Meeting Notes</h2>
<h3>Meeting 1 — Tuesday, September 2, 2026</h3>
<p><strong>Attendees:</strong> Full team</p>
<p><strong>Decisions made:</strong></p>
<ul>
<li><strong>Contact info:</strong> Collected contact information for every team member.</li>
<li><strong>Weekly meeting times:</strong> Agreed to meet as a team on <strong>Wednesdays 1:00–2:00 PM</strong>, and to meet with our <strong>TA on Fridays 9:00–10:00 AM</strong>.</li>
<li><strong>Communication:</strong> Team will communicate through <strong>Slack</strong>.</li>
<li><strong>Repository:</strong> Team will create a <strong>GitHub repository</strong> for all code and documentation.</li>
<li><strong>Language:</strong> Project will be developed in <strong>C++</strong>.</li>
<li><strong>Front end:</strong> The user interface will be built with <strong>Qt</strong>.</li>
</ul>
<p><strong>Action items:</strong></p>
<ul>
<li>[ ] Create the shared Slack workspace/channel and add all members</li>
<li>[ ] Create the GitHub repository and add all members as collaborators</li>
<li>[ ] Everyone fill in their contact info and Slack handle in the team table above</li>
<li>[ ] Set up the initial Qt/C++ project skeleton</li>
</ul>
<hr>
### Meeting 2 — Friday, September 11, 2026
**Attendees:** Full team
 
**Items completed (with hours):**
 
- Created the shared Slack workspace/channel and added all members — *Will (1–1.5 hr)*
- Created the GitHub repository and added all members as collaborators — *Aidan (0.5 hr)*
- Collected everyone's contact info — *Full team (0.5 hr)*
**Decisions made:**
 
- **Effort estimation:** Agreed on how we determine person-hour estimates — documented in full on the [Person-Hours Estimation](Person-Hours-Estimation) page (Use Case Points method, cross-checked with a bottom-up task estimate).
- **Roles:**
  - Frontend Developer: Jaydee
  - Backend Developers: Ethan, Zackary
  - Project Manager: Will
  - Quality Testing: Lea
  - Technical Lead: Didier
  - Version Control & Code Quality: Aidan
- **Workflow / data-flow pipeline:**
  - **Input Handler:** event list → array of `(coordinate, action)`
  - **Backend:** takes the array, stores the data
  - **Logic Handler:** takes the data, computes the outcome of the input → object (`flag`, `number`, `mine` = loss, or `full map revealed` = win)
  - **Frontend:** takes the objects and displays the result to the user
- **Workload split:**
  - Quality Testing → User Interface and Input
  - Backend Developers → Logic Handler and Board Manager
  - Quality Testing → tests code as it is created
  - Technical Lead → ensures all parts work together and leads demos
**Action items:**
 
- [ ] Create the frontend interface
- [ ] Enable intake of user input
- [ ] Implement functional game logic
- [ ] Implement board information storage

</body>