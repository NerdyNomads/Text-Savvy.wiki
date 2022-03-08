# Feature: [Account Creation and Management](https://github.com/NerdyNomads/Text-Savvy/issues/86)

## User Stories: [Create an Account](https://github.com/NerdyNomads/Text-Savvy/issues/18) #18

**Scenario**: As a user, I want to be able to create an account so I can log in from any device.

* Given I’m in the role of guest user
* I open the Text Savvy webpage
* Since I do not have an account, I click on the Sign Up button.
* Then the system shows me the Sign Up form containing “Email address” and “Password” fields, which are required.
* I fill in the “Email address” field with a valid Email address.
* And fill in the “Password” field with my password
* Then I click the “Continue” button
* Then the system should create an account for me.
* The system shows an authorization page.
* When I click on the “Accept” button, the system shows the home page of Text Savvy, indicating a successful login.

## User Stories: [Login to View Saved Texts/Workspaces](https://github.com/NerdyNomads/Text-Savvy/issues/20) #20

**Scenario**: As a user, I want to be able to login to my account to view my saved texts and workspaces.
* Given I’m in the role of a registered user
* I open the Text Savvy webpage
* The system shows the Login to Text Savvy form containing “Email address” and “Password” fields, which are required
* When I fill in the “Email address” field with my registered Text Savvy Email address
* And I fill in the “Password” field with my password
* Then click on the “Continue” button,
* The system shows the home page of Text Savvy, indicating a successful login

# Feature: [Highlight and Save Text](https://github.com/NerdyNomads/Text-Savvy/issues/87)

## User Stories: [Revisit Page From Saved Text](https://github.com/NerdyNomads/Text-Savvy/issues/21) #21

**Scenario**: As a user, I want to be able to trace back to the source of the text saved.
* Given I’m in the role of a registered user
* I open the Text Savvy webpage
* I navigate to a text that I’m interested in
* I can click on the chain symbol on the text box and it will copy the link to my clipboard
* Or I can click on the text and a pop-up will appear in which I can also copy the link to my clipboard
* Once the link is in my clipboard, I can just paste it in a chrome browser

## User Stories: [Manually Add Text](https://github.com/NerdyNomads/Text-Savvy/issues/85) #85

**Scenario**: As a user, I want to be able to manually add text to the database.
* Given I’m in the role of a registered user
* I open the Text Savvy webpage and log in to my account
* I navigate to the card that says “Add Text” and click on it
* In the large box that says “Enter Text…” I type in the text that I want to save, which is required.
* In the small box below, I can add a source

# Feature: [Browser Extension](https://github.com/NerdyNomads/Text-Savvy/issues/88)
## User Stories: [Highlight and Save Text](https://github.com/NerdyNomads/Text-Savvy/issues/25) #25

**Scenario**: As a user, I want to be able to highlight text from a different site and save the text into a workspace.
* Given I’m in the role of a registered user
* I navigate to a website with some text I am interested in saving later
* I highlight the interesting text and right click
* In the context menu that pops up, I hover my mouse over “Add to Workspace”, then select the workspace I would like to add the text to.
