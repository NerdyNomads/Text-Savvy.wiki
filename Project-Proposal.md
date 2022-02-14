# COMP 4350 (A01) Software Engineering - Project Proposal        

**Instructor:** Prof. Shaowei Wang

**TA:** MD. Ashraf Uddin                                                

**Group:** Nerdy Nomads

**Members:**
* Faith de Leon
* Reymel Eusebio
* Marielle Manlulu
* Joshua Moreira
* Emmanuel Valete

# Text Savvy
Text Savvy is a web application with a browser extension that allows users to save important blocks of text in a centralized workspace where they can easily access, categorize and share their saved text with other users!

## Vision
Our goal is to help different types of users, such as academics, book enthusiasts, journalists, and anyone else who wants to store their text on-the-go and give them the ability to organize and share the information they acquire from different websites. To know more about our potential stakeholders, see Stakeholders section below. 

## Summary

## Stakeholders
#### Academics
An academic, like a student or a researcher, can create an account to keep track of information that they need for school or research purposes. These can include text from course notes, textbooks, or academic papers. By creating workspaces, they can organize these texts into groups like: references that they can cite or notes for a specific subject.

#### Book Enthusiasts
A book enthusiast who reads online can create workspaces for each book that they have read or are currently reading. If they see a quote that they like, they can highlight the text and save it into the workspace for that book. They can also separate workspaces based on a quote's theme, like inspiring, romantic, or comedic. 

#### Journalist
A journalist, like a reporter or newsperson, can create an account to keep track of information that they are collecting from notable sources. These would include sources of notable organizations, academic journals, or statistical information. They can create separate workspaces to organize the different types of information that they have gathered, like current events, top stories, or academic/statistical findings.


The application includes a number of core features to make our goal possible. This includes account creation, workspace creation, shareable workspaces, a browser extension and a way to highlight and save texts. To know more about these core features, see Main Features below.

# Main Features

### Account Creation and Management
   - Users will be able to create an account that their text will be linked to. This will allow users to visit their workspace with any device.

### Create a Workspace
   - This will allow users to create different work spaces where different related blocks of text can be grouped together.

### Share Workspaces with others
   - This application will be able to share the workspaces with others for collaboration. This will include different levels of access (e.g. Read access only, Contributor).

### Highlight and Save Text
   - Users will be able to highlight some text blocks on the screen, and right click to bring up a menu to save the text.

### Browser Extension
   - This will include a simplified version of the key features from the web application (e.g., save texts, sign-in/log out, settings, create/select workspace, home button linked to web page).

### Non-functional Feature
   - This application will respond to 1000 user requests across 100 different accounts per minute concurrently.

# Technologies

1. **React** - for front-end framework so that we can implement UI
2. **Node.js (potential)** - a javascript run-time environment
3. **Express.js (potential)** - a framework for our back-end API
4. **MongoDB (potential)** - for storing our data

#### Other tools and technologies we plan to use:
5. **Chrome Extension API** - To keep our scope narrower, we only plan to build a project that only compatible with chrome extension
6. **Github Actions (potential)** - for automation builds
7. **Figma (potential)** - for pre-development UI mockups
8. **ESLint** - for enforcing linter rules to keep our code consistent throughout the project
9. **Auth0 (potential)** - a service for handling user accounts and for providing an interface for sign-in / sign-up.


# User Stories

1. **Create Accounts and Login**
   * As a user, I want to be able to create an account so I can log in from any device.
   * As a user, I want to be able to login to my account so I can view my saved texts and workspaces.
   * As a user, I want to be able to see who I am sharing a particular workspace with so I can know who has access to my saved text.

2. **Saving texts (highlight -> save text)**
   * As a user, I want to be able to highlight text from a different site and save the text into a workspace so I can revisit that text later when I need to.
   * As a user, I want to be able to save the source or reference of the text that I collected.
   * As a researcher, I want to be able to quickly save important text pertaining to my topic and get on with the next set of information.

3. **Create and manage workspaces**
   * As a user, I want to be able to create a new workspace so that I can organize my saved texts.
   * As a user, I want to be able to edit/move my workspaces so that I can categorize my notes and stay organized.

4. **Shareable workspaces**
   * As a user, I want to be able to enter a link to view another user’s workspace so that I can view the owner’s workspace.
   * As a user I want to be able to ask for permission to access another user’s workspace so that I can contribute to it.

5. **Browser Extension**
   * As a user, I want to be able to quickly and seamlessly save notes I acquired from different sites so that my reading momentum does not get disrupted.
   * As a user, I want to be able to sign in as well as log out of my account quickly after my session of research.
   * As a user, I want to be able to change the settings of the extension and anything else important pertaining to the application.
   * As a user, I want to be able to quickly create and/or select the workspace that I will be working in.
   * As a user, I want to be able to access the web application with a click of a button.

