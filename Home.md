<h1> KMT Group:</h1>
<h2> Marqui Martin,Ted Smith III, Kumar Subedi, Andrew Welsh</h2>
 


 
KMT Final Project 
 
Software Quality Assurance Plan
 
 
Version: (1)                                                                                    Date: (05/21/2017)

 







Document History and Distribution
 
 
1.   Revision History
 
Revision # Revision Date
Description of Change
Author<br>
 1
 10th.May.2017
Completed Group 1 of refactoring
 Ted Smith III<br>
 2
 11th.May.2017
Completed Group 2 of refactoring
 Ted Smith III<br>
 3
 12th.May.2017
Build complexity changed by refactoring. 
 Kumar Subedi<br>
 4
 13th.May.2017
Reduced Complexity of SimpleCombatModel class
 Kumar Subedi<br>
 5
13th.May.2017
Reduced the complexity of the model package classes
 Kumar Subedi<br>
 6
 13th.May.2017
Last set of Refactor Changes, lowered good amount of the complexity. 
 Ted Smith III<br>



7 
13th.May.2017
Refactored model.pathfinding package.
Kumar Subedi<br>
8 
13th.May.2017
Refactored code in network package. 
Kumar Subedi<br>
9 
13th.May.2017
Refactored Option Package
Kumar Subedi<br>
10
14th.May.2017
Refactord Playlist.java
Kumar Subedi<br>
11
14th.May.2017
Add Folder for Test Placement
Ted Smith IIII<br>
12
15th.May.2017
Changes to Terrain Generator. 
Andrew Welsh<br>
13
17th.May.2017
Created Tests. 
Ted Smith III<br>
14
17th.May.2017
Last Test for MapViewer
Ted Smith III<br>
15
18th.May.2017
Attempt Corruption (Feature) Addition
Ted Smith III<br>
16
21st.May.2017
Added Additional Feature to Project
Ted Smith III<br>



Table of Contents<br>
1.Introduction............................................................................................<br> 
2.Test Items.............................................................................................. 2<br>
3. Features To Be Tested...........................................................................6<br>
4. Features Not To Be Tested.....................................................................7<br>
5. Approach............................................................................................... 8<br>
6.  Pass / Fail Criteria.................................................................................. 9<br>
7. Testing Process...................................................................................... 10<br>
8. Environmental Requirements...................................................................12<br>
9. Change Management Procedures.............................................................14<br>
  	
 
 
 
 
 
 
 
 
 











<h3>1.   Introduction</h3>
 


 

 
The Software Test Plan (STP) is designed to prescribe the scope, approach, resources, and schedule of all testing activities. The plan must identify the items to be tested, the features to be tested, the types of testing to be performed, the personnel responsible for testing, the resources and schedule required to complete testing, and the risks associated with the plan.
 
<h4>1.1 Objectives</h4>

  <h4>  1.2 Testing Strategy</h4>
Testing is the process of analyzing a software item to detect the differences between existing and required conditions and to evaluate the features of the software item. 
Specific test plan components include:
Each member will be assigned 9 packages where each class will have methods refactored until a cyclomatic complexity of 7 is reached for each class.
Each member will make note of 5 methods in assigned group of packages with the highest cyclomatic complexity
Refactor until the highest cyclomatic complexity in our packages are 7
Generate unit tests that will test the 5 selected methods. By testing the most complex methods, the testing of method calls will also occur.
Run a coverage test until a 90% coverage is achieved.
Add a new feature 
    <h4> 1.3 Scope</h4>

Testing will be performed at several points in the life cycle as the product is constructed. Testing is a very 'dependent' activity. As a result, test planning is a continuing activity performed throughout the system development life cycle. Test plans must be developed for each level of product testing.
 
 
<h3>2.   Test Items</h3>

·     
  <h4>2.1 Program Modules</h4>
Out of all the classes assigned to each member they are required to select five of the most complex methods and perform unit test. <br><br>
Member 1 <br>
Net.sf.freecol.client.gui.plaf 
Net.sf.freecol.client.gui.video
Net.sf.freecol.client.networking
Net.sf.freecol.common
Net.sf.freecol.common.debug
Net.sf.freecol.common.i18n
Net.sf.freecol.common.io
Net.sf.freecol.common.io.sza
Net.sf.freecol.common.logging


Member 2

Net.sf.freecol.common.model
Net.sf.freecol.common.model.mission
Net.sf.freecol.common.model.pathfinding
Net.sf.freecol.common.networking
Net.sf.freecol.common.option
Net.sf.freecol.common.resources
Net.sf.freecol.common.sound
Net.sf.freecol.common.util
Net.sf.freecol.common.metaserver

Member 3<br>
Net.sf.freecol.server
Net.sf.freecol.server.ai
Net.sf.freecol.server.ai.goal
Net.sf.freecol.server.ai.mission
Net.sf.freecol.server.control
Net.sf.freecol.server.generator
Net.sf.freecol.server.model
Net.sf.freecol.server.networking
Net.sf.freecol.tools

  Member 4	

Net.sf.freecol
Net.sf.freecol.client
Net.sf.freecol.client.control
Net.sf.freecol.client.gui 
Net.sf.freecol.client.gui.action
Net.sf.freecol.client.gui.animation 
Net.sf.freecol.client.gui.menu  
Net.sf.freecol.client.gui.option 
Net.sf.freecol.client.gui.panel


<h3>3. Features To Be Tested</h3>

The packages assigned are searched through for the most complex methods. We can not write unit tests for each one, so we chose five of them to write unit tests for. Due to too many dependencies between method calls and constructors, we had to abandon testing methods.


<h3>4. Features Not To Be Tested</h3>
These packages do not contain methods that will be tested because the cyclomatic complexities are not as high as the most complex.<br>

- Net.sf.freecol.client.gui.plaf
- Net.sf.freecol.client.gui.video
- Net.sf.freecol.client.networking
- Net.sf.freecol.common
- Net.sf.freecol.common.debug
- Net.sf.freecol.common.i18n
- Net.sf.freecol.common.io
- Net.sf.freecol.common.io.sza
- Net.sf.freecol.common.logging
- Net.sf.freecol.common.model
- Net.sf.freecol.common.model.mission
- Net.sf.freecol.common.model.pathfinding
- Net.sf.freecol.common.networking
- Net.sf.freecol.common.option
- Net.sf.freecol.common.resources
- Net.sf.freecol.common.sound
- Net.sf.freecol.common.util
- Net.sf.freecol.common.metaserver
- Net.sf.freecol.server
- Net.sf.freecol.server.ai
- Net.sf.freecol.server.ai.goal
- Net.sf.freecol.server.ai.mission
- Net.sf.freecol.server.control
- Net.sf.freecol.server.generator
- Net.sf.freecol.server.model
- Net.sf.freecol.server.networking
- Net.sf.freecol.tools

- Net.sf.freecol
- Net.sf.freecol.client
- Net.sf.freecol.client.gui.action
- Net.sf.freecol.client.gui.animation 
- Net.sf.freecol.client.gui.menu  
- Net.sf.freecol.client.gui.option 

<h3>5.Approach</h3>
Our first approach is unit testing, integration testing, and finally gameplay testing. 
Unit testing is the idea of testing and straining a particular module to ensure the test cases we assigned are passed. In this case, our test cases are explicitly outside the boundaries of the intended function. A successful unit test is assumed only if all test cases that are being applied to the method pass. We create a set of test cases that are sure to be successful for the non-changed method or class, from that any changes that we make to the code will be tested against those test cases. 
Integration testing is the idea of testing class dependencies. Each class is dependent upon another class for full functionality, so we create a test suite for all the classes and test those dependencies to ensure any change to a specific module did not affect the overall functionality of the program. The same circumstances apply to the integration testing portion. 
User Testing is seeing the changes we made to in the code work in real-time. During this test, we play the game to analyze the real-time effects that any of the code we would have on the in-game world and gameplay. 
If we committed a change to the code and the test cases passed on the unit and integration level with test cases we assigned to it, it’s a clear indication to redefine our test cases. If any changes to the code do not pass the unit and integration testing level, then we have probably have a fault within the changed code. 

 
 <h4>5.1 Component Testing</h4>
 Create unit test based off of packages with methods whose cyclomatic complexities are higher.      	
 
<h3>6.Pass / Fail Criteria</h3>
The criteria for determining whether an item has passed or failed, relies on the effect that’s being shown once the game is built and ran. An item that passed a unit and integration test, but affects the game in an unintentional way has failed. We need to ensure all changes to code manipulate the behaviour of the game to function according to our intentions. 
 
<h4>6.1 Suspension Criteria</h4>
If and when, a particular method or element of the refactored code changed the intent of the function, as such, we would suspend all activity on other methods and functions to focus on the element or function that caused such a significant fault. 
 
<h4>6.2 Resumption Criteria</h4>
Once the particular function/method that caused a deviation from the user requirements is resolved, only after that can resumption of neglected (suspended) items begin. 

 
<h4> 6.3 Approval Criteria</h4>

The conditions that are needed to approve test results include successful unit and integration testing, as well as, obvious/clear display of a fully functional game with changes in code being intentional and explicit. 
 
<h3>7. Testing Process</h3>
Run metric test
Improve sections with cyclomatic complexity greater than 7
Create unit tests for 5 of the most complex methods
Use eclemma to test coverage based 


<h4>7.1 Test Deliverables</h4>

A set of explicit input and outputs. 
Changes to the set of inputs and outputs. 
The set of tested classes and methods. 
The set of successfully tested classed and methods. 
Formal plan summarizing the work of the project. 
Metrics of the complexity of individuals java classes.  
 
<h4>7.2 Testing Tasks</h4>

In order to use the  eclemma tool to test the coverage there has to be some kind of unit test to which test if every part of the method is actually being used.
 
<h4>7.3 Responsibilities</h4>

None of the staff had explicit roles, each person contributed to the refactoring, testing, and administration phase. 

The refactoring/testing phase took the largest portion of time, 2 weeks. The administration aspect took a the shortest amount of time, 3 days. 

<h4>7.4 Resources</h4>

 
Most resources were thrown into the refactoring and testing phase.

The specific tools used for the refactoring and testing phase were Eclemma in Eclipse. This resources were used by all members of the group. 

Any administrative and supportive tasks such as documenting, was handled in Google Docs. Which was used by all members of the group. 


<h4>7.5 Schedule</h4>

May 10th 
The completion of group 1 refactorings<br>
May 11th
The completion of group 2  refactorings <br>
May 12th
Build complexity changed by refactoring<br>
May 13th
Reduced Complexity of SimpleCombatModel class
Reduced the complexity of the model package classes
Last set of Refactor Changes, lowered good amount of the complexity. 
Refactored model.pathfinding package.
Refactored code in network package. 
Refactored Option Package<br>
May 14th
Refactored Playlist.java
Add Folder for Test Placement<br>
May 15th
Changes to Terrain Generator. <br>
May 17th
Created Tests. 
Last Test for MapViewer<br>
May 18th
Attempt Corruption (Feature) Addition<br>
May 21st
Added Additional Feature to Project<br>







 
<h3>8. Environmental Requirements</h3>
  	
 
<h4>8.1 Hardware</h4>


The hardware needed for this project is listed below:
- computer with internet access
 
<h4>8.2 Software</h4>

 The software needed for this project is listed below:
- Eclipse Neon
- Code pro plugin
- Junit
- Git
- Github desktop app
- Java jdk

<h4>8.3 Security</h4>


There was no security testing done.
 
<h4>8.4 Tools</h4>


The special tools used for this project are listed below with a description of its contribution:
- Eclipse Neon
  * This is an IDE used for java development. Its main purpose was to give us an area to view the full java project, build it, edit it, and to give access to code analysis tools.
- Git and Github Desktop
  * These pieces of software were used to connect each member to the remote repo.  This repo hold all of the users’ changes, and manages it in a way that will all each person to edit at the same time. 
- Code Pro
  * This is a plugin used within eclipse. It was used to look at the statistics related to the code. It helped the team determine the complexity of the code.
- Junit
  * This is a plugin used to generate unit tests for the java code. This plugin allows the developer to view a report of the outcomes of tests too.
 
<h4>8.5 Risks and Assumptions</h4>


Refactoring Issues
   - There was a possibility that new issues would arise from refactoring the code. We needed to make sure that we did not change the semantic meaning after every refactor. 
   - We paid close attention to the results of junit tests after git commits to make sure that the code had no new fails. If it did, we would have to look at the commit for the issue, and then fix it. <br>

Junit Addition Issues
   - There was a possibility that adding junit tests could cause new failures to appear in the results. This would mean that the original code had issues, that would require new fixes. We could attempt to fix it, but would most likely have to just make a note of it.<br>

Feature Addition Issues
   - There was a possibility that adding a new feature would cause the code to fail its build. Also, trying to add new code to a preexisting class was difficult due to too many dependencies between classes.
   - The fix for this issue is to add our own new feature directly to the main method. Do not try to add code to preexisting classes.
 
<h3>9. Change Management Procedures</h3>
 


- Refactoring
   * Since we were pressed for time, refactorings of methods with higher complexities was paused.
- Unit testing
   * At this time the process of working on junit tests began
   * Testing had to be abandoned since  components were extremely interdependent
- Additional Feature
   * At this time the process of working on the additional feature began
   * Due to the fact that components are extremely interdependent, the additional feature had to be completely independent of the components
 
 
 
