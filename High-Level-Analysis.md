Welcome to the INET-Monday-Fall2023-Team-3 wiki!

# High Level Context Analysis Diagram


<img width="1065" alt="image" src="https://github.com/gcivil-nyu-org/INET-Monday-Fall2023-Team-3/assets/46698580/44fce800-4815-4092-807c-90c0a60e3ba7">


# User Persona

## Student

In our application, students are the main users who create graphs to organize their projects, curriculum paths, etc. Students can register on our application, edit, and manage their information. In addition to this, students can share their graphs with others, view graphs shared with them, and comment on the graphs of other students. The students can get suggestions or tips from the advisor and administrators on how to modify their respective graphs if needed.

Our app provides predeifned courses node craeted from NYU syllabuses for students to choose from and create nodes. The dependency of courses will also be provided and displayed on the graph if them are in our database. Students can also create dependency themselves, as the requirements of courses may change. Meanwhile, for all the predefined courses in our database, our app provides forum for each individual course for student and faculties to discuss. This will help students with course selection.

## Advisor

Advisors could see the course arrangement graphs shared by students, and then review those graphs. They can leave comments(like suggestion and reminders) on the graph, and discuss with students. Besides, advisors can leave suggestions on the forum for individual courses to help students with course selection. More importantly, just like normal users,  advisors can also use our app the manage their daily tasks.

## General Users

Our program is open to general users beyond the scope of college students - anyone who wants to use the program to organize their projects or tasks. Like students, general users can create tasks and dependencies and share their graphs with others. The only thing they do not have access to, compared to the students and advisors, is the the course database. General users will not see the pre-defined classes. Instead, they will create their custom tasks (nodes) and add dependency edges between the nodes.


# Epics

## Account Registration & Management - User 

Users(including students and faculties) can register on our website by providing a username and password(or through NYU ID Authentication). They can log in to our website with the account they created, and edit their profile, identities, and preferences.
- As a User, I would like to be able to register an account with my personal information, so that everything I made on this website will be saved for later use.
- As a Registered User, I would like to be able to log into the website using my login credentials, so that I can see all the saved contents.
- As a Registered User, I would like to be able to modify my account information, so that I can keep them accurate.

## Graph Management

Users can see graphs they created and graphs shared by others on their personal profile page. They can also create a new graph or choose to edit one existing graph. They can make changes to the graph, like inserting a node, deleting a node, adding dependency, and so on.
- As a Registered User (Student), I would like to be able to see all the graphs I have created on the profile page, so that I can view all my previous graphs
- As a Registered User (Student), I would like to be able to create a new graph by clicking on the “Create New Graph” button on the account page, so that I can actually use the application.
- As a Registered User (Student), I would like to be able to create multiple graphs, so that I can manage different kinds of work flows.
- As a Registered User (Student), I would like to be able to click on an existing graph on my account page to see everything I defined for that graph, so that I can revisit what I’ve created before.

## Node Management

Users can create nodes by either entering node information or selecting from our predefined database.  They can reorganize the nodes by simply dragging them.
- As a Registered User (Student), I would like to be able to add nodes by clicking a button, so I can populate the graph with nodes.
- As a Registered User (Student), I would like to be able to delete nodes, so I can remove unwanted nodes.
- As a Registered User (Student), I would like to be able to drag the nodes by pressing on them and move my cursor, so that I can organize the nodes.
- As a Registered User (Student), I would like to be able to see a list of predefined course nodes on the screen, so that I can add them to my graph.
- As a Registered User (Student), I would like to be able to input custom names and descriptions for the nodes, so that I can add my own nodes to the graph.
- As a Registered User (Student), I would like to be able to see the added node in the graph, so that I know that the node is being added to the current graph.

## Edge Creation
Users can also easily drag lines between nodes which indicates their dependency. The dependency defined in our database will be automatically created on the graph.
- As a Registered User (Student), I would like to be able to drag to create directed edges between different nodes, so that I know that there is a dependency between the two nodes.
- As a Registered User (Student), I would like to be able to delete directed edges between different nodes, so that I can edit the dependencies I added.
- As a Registered User (Student), I would like to be able to see all the predefined edges being added to the graph when I add a predefined node to the graph, so that I can keep track of the requirements of the school.
## Dependency Verification
Users can easily check for missing dependency. 
- As a Registered User (Student), I would like to be able to get warnings on missing dependencies in the graph by clicking the “Check Dependency” button, so that I can know if my graph is correct or not.
## Graph Autosave
The graph edited by users will be autosaved every 1 minute. 
- As a Registered User (Student), I would like to be able to automatically save the graph I made, so that I won’t lose the graph by accident.

## Graph Sharing

Users can share their graph with others either by link or by clicking the share button. With the link, others can only see the graph without comments. Meanwhile, users can set a graph private or public. Only public graphs can be shared by link.  Moreover, if users use the share button to share, they can customize the permission levels.
- As a Registered User (Student), I would like to be able to share my graph with others by copying a link, so that others can reference my graph as well.
- As a Registered User (Student), I would like to be able to customize what others can do to my graph when sharing, so that my graph doesn't get messed up by others.
- As a Registered User (Student), I would like to be able to see all the graphs shared by others and clicked by me on the account page, so that I can revisit them.

## Graph Commenting
Users can leave comments on their own graphs and the graphs they have access to. In this way, they will benefit from communicating with others. 
- As a Registered User (Student), I would like to be able to see all the comments on my graph, so that I can see others’ recommendations and ideas about my graph.
- As a Registered User (Student and Advisor), I would like to be able to leave comments on others’ graphs shared with me, so that I can communicate my thoughts with others.
## Node Commenting
Users can view course evaluations so that they can decide on whether to take those courses.
- As a Registered User (Student), I would like to be able to click on a course node and see all the comments about that course.
