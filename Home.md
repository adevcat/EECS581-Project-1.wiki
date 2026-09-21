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
<h3>Meeting 2 — Friday, September 11, 2026</h3>
<p><strong>Attendees:</strong> Full team</p>
<p><strong>Decisions made:</strong></p>
<ul>
<li><strong>Effort estimation:</strong> Agreed on how we determine person-hour estimates — documented in full on the <a href="Hour-Estimation">Person-Hours Estimation</a> page (Use Case Points method, cross-checked with a bottom-up task estimate).</li>
<li><strong>Roles:</strong>
  <ul>
  <li>Frontend Developer: Jaydee</li>
  <li>Backend Developers: Ethan, Zackary</li>
  <li>Project Manager: Will</li>
  <li>Quality Testing: Lea</li>
  <li>Technical Lead: Didier</li>
  <li>Version Control &amp; Code Quality: Aidan</li>
  </ul>
</li>
<li><strong>Workflow / data-flow pipeline:</strong>
  <ul>
  <li><strong>Input Handler:</strong> event list → array of <code>(coordinate, action)</code></li>
  <li><strong>Backend:</strong> takes the array, stores the data</li>
  <li><strong>Logic Handler:</strong> takes the data, computes the outcome of the input → object (<code>flag</code>, <code>number</code>, <code>mine</code> = loss, or <code>full map revealed</code> = win)</li>
  <li><strong>Frontend:</strong> takes the objects and displays the result to the user</li>
  </ul>
</li>
<li><strong>Workload split:</strong>
  <ul>
  <li>Quality Testing → User Interface and Input</li>
  <li>Backend Developers → Logic Handler and Board Manager</li>
  <li>Quality Testing → tests code as it is created</li>
  <li>Technical Lead → ensures all parts work together and leads demos</li>
  </ul>
</li>
</ul>
<p><strong>Action items:</strong></p>
<ul>
<li>[ ] Create the frontend interface</li>
<li>[ ] Enable intake of user input</li>
<li>[ ] Implement functional game logic</li>
<li>[ ] Implement board information storage</li>
</ul>
<hr>
<h3>Meeting 3 — Friday, September 18, 2026</h3>
<p><strong>Attendees:</strong> Full team</p>
<p><strong>Time:</strong> 9:00–10:00 AM</p>
<p><strong>Place:</strong> Eaton 3002</p>
<p><strong>Items completed:</strong></p>
<ul>
<li>Created the frontend interface (Jaydee)</li>
<li>User input intake (Jaydee and Will)</li>
<li>Board information storage (Zackary)</li>
<li>Functional game logic created (Ethan and Will)</li>
<li>Working demo and program comments (Lea and Will)</li>
<li>Project and data-flow diagrams (Didier)</li>
</ul>
<p><strong>Decisions made:</strong></p>
<ul>
<li><strong>Add to diagrams:</strong> Better representation of how data flows.</li>
</ul>
<p><strong>Action items:</strong></p>
<ul>
<li>[ ] Improve and test build instructions</li>
</ul>
<hr>
<h2>Time Tracking</h2>
<table><thead>
  <tr>
    <th></th>
    <th>Will Godderz</th>
    <th>Jaydee Brown</th>
    <th>Lea Sulthana Syed</th>
    <th>Aidan Bergeman</th>
    <th>Zackary Rhodes</th>
    <th>Ethan Gao</th>
    <th>Didier Carrillo</th>
  </tr></thead>
<tbody>
  <tr>
    <td>9/2/2026</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
  </tr>
  <tr>
    <td>9/3/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/4/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/5/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/6/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/7/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/8/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/9/2026</td>
    <td></td>
    <td></td>
    <td>1 hour</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/10/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/11/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/12/2026</td>
    <td></td>
    <td>4 hours</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/13/2026</td>
    <td></td>
    <td>2 hours</td>
    <td></td>
    <td></td>
    <td></td>
    <td>1.5 hours</td>
    <td></td>
  </tr>
  <tr>
    <td>9/14/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td>1 hour</td>
    <td></td>
    <td></td>
    <td>1 hour</td>
  </tr>
  <tr>
    <td>9/15/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>0.5 hours</td>
    <td>3 hours</td>
  </tr>
  <tr>
    <td>9/16/2026</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>3 hours</td>
  </tr>
  <tr>
    <td>9/17/2026</td>
    <td>4.5 hours</td>
    <td>1 hour</td>
    <td>3 hours</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/18/2026</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
    <td>1 hour</td>
  </tr>
  <tr>
    <td>9/19/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td>3 hours</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9/20/2026</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>3 hours</td>
  </tr>
</tbody></table>