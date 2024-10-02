# WorkSphere - Detailed Design

## Project Overview

### Problem Description and Solution
A platform or mobile application is required to centralize and personalize information about future events according to users' interests. Currently, event information is fragmented, making access and organization difficult. The platform will allow personalized searches, send notifications with updated information, and facilitate both ticket purchases and event registration. Additionally, it will integrate social interaction features and generate a QR code that will be sent via email, optimizing the verification process when entering events. The goal is to improve the user experience in planning and attending events of interest.

### Agile Methodology and Practices

#### Proposed Agile Framework: Scrum
Scrum is one of the most widely used and effective agile frameworks for software development projects, especially when the scope and requirements of the project may evolve over time. In this case, since the project involves multiple functionalities (personalized searches, notifications, social interaction, QR code generation), Scrum allows for the iterative and flexible management of these developments, delivering value to the end user in short cycles and obtaining continuous feedback.

#### Agile Practices to Use and Justification

- **Sprint Planning:**
  - **How it will be used:** Before each sprint, the team will conduct a planning session to define which user stories will be included in the sprint. Efforts will be estimated using the story points estimation technique (in Fibonacci), prioritizing based on user value and technical complexity.
  - **Justification:** It allows the team to focus efforts on specific and achievable deliverables within a time frame (usually 2 weeks), ensuring constant and manageable progress.

- **Sprint Review:**
  - **How it will be used:** At the end of each sprint, a review will be conducted to showcase what has been completed. Stakeholders will be able to see progress and provide feedback on the product increments.

- **Backlog Refinement:**
  - **How it will be used:** Continuous review of the product backlog to ensure that user stories are clear, prioritized, and ready to be worked on in upcoming sprints.
  - **Justification:** Keeps the backlog organized and relevant, facilitating more effective sprint planning.

- **Definition of Done (DoD):**
  - **How it will be used:** The team will clearly define what it means for a user story to be "done," including criteria such as complete testing, proper documentation, and QA approval.

### Project Team and Roles

| Person             | Contact                      | Role                             |
|--------------------|------------------------------|----------------------------------|
| Esteban Salazar    | esalazaro@eafit.edu.co       | Scrum Master / Coordinator       |
| Samuel Santamaria  | ssantamars@eafit.edu.co      | Developer                        |
| Alejandro Osorno   | jaosornob@eafit.edu.co       | Developer                        |
| Juan Pablo Betancourt | jpbetancoa@eafit.edu.co    | Developer                        |

## Target Audience and Context

![Image1](https://github.com/user-attachments/assets/cca0b4d4-2750-4a73-aa1a-f3939df032da)

### Interaction Process Description

- **User Journey**

![Image2](https://github.com/user-attachments/assets/67acfef7-6cfe-4e4a-a437-08f875691cd1)

- **User Persona**

![Image3](https://github.com/user-attachments/assets/75523f89-d8b1-48b0-b8e1-eb2caa4d56b2)

- **Use Cases**

![Image4](https://github.com/user-attachments/assets/f789d9aa-4d1d-4889-bd10-24eb74b60a95)

- **Sequences**

![Image5](https://github.com/user-attachments/assets/c804f94f-b314-4f6a-a5c7-97507f612680)

- **Classes**

![Image6](https://github.com/user-attachments/assets/e2c11e25-74fc-42db-933d-e4c5250924a4)

- **Preconceptual Schema**

![Image7](https://github.com/user-attachments/assets/46e05394-c72f-4b75-84bc-69f485f95665)

### Glossary of Terms

- **Information Centralization:** The process of consolidating scattered event information in one place to facilitate access and organization.
- **Content Personalization:** Adapting the information presented to the user according to their preferences and past behaviors to improve the relevance of suggested events.
- **Personalized Notifications:** Alerts sent to the user about updates, reminders, or new events that match their interests.
- **Social Interaction:** Features that allow users to share events, connect with other attendees, and participate in related discussions.
- **QR Code:** A two-dimensional barcode that stores information and is used for quick verification of event entry through scanning.
- **User Experience (UX):** The quality of the user's interaction with the platform, including ease of use, accessibility, and overall satisfaction.

## Needs Assessment

### Information Collection

### Session #001 - Date: 09/08/2024

| **Element**                          | **Description**                                                                                                                                          |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Description of Technique Used**    | Scrum Meeting: A sprint planning session was used to define tasks and objectives for the sprint.                                                         |
| **Evidence of Session Completion**   | Meeting minutes, screenshots of the Github backlog with prioritized stories, attendee list.                                                              |
| **Session Participants**             | All                                                                                                                                                      |
| **Topics Discussed**                 | Sprint scope definition, user story prioritization, story point estimation, task assignment.                                                              |
| **Conflicts Presented**              | Differences in story point estimation among developers. Resolved through a discussion facilitated by the Scrum Master.                                   |
| **Session Conclusions**              | Sprint planned with 5 agreed-upon user stories. An additional meeting was scheduled for mid-sprint backlog refinement.                                    |
| **Information Collected**            | Prioritized user stories, list of assigned tasks, agreement on the definition of done (DoD) for this sprint's stories.                                    |


### Background Exploration and Similar Applications

#### Eventbrite

![image](https://github.com/user-attachments/assets/f81d2ca6-0fd2-47d1-a300-34ff67d66b2f)

- [Eventbrite](https://www.eventbrite.co)
- **Description:** Eventbrite is a comprehensive event management platform that allows users to explore, create, and promote local events. It offers solutions from event registration to payment processing.
- **Differences from WorkSphere:** WorkSphere specializes in professional development and networking events, all of which are free for users.

#### Whova

![image](https://github.com/user-attachments/assets/bee3cee6-43b8-4f53-8fc0-10658b7f8a16)

- [Whova](https://whova.com/)
- **Description:** Whova is an event app that facilitates the management of conferences, exhibitions, and meetings. It offers real-time interaction tools such as chats and polls, and allows organizers to customize the event experience.
- **Differences from WorkSphere:** WorkSphere offers more detailed and personalized analysis, allowing organizers to manage events with greater precision.

#### Eventscase

![image](https://github.com/user-attachments/assets/577ef100-e03d-4075-854c-e37cdc8754e1)

- [Eventscase](https://eventscase.com/es/)
- **Description:** Eventscase is a complete platform for managing in-person, virtual, and hybrid events. It offers a wide range of tools for planning, promoting, and executing events.
- **Differences from WorkSphere:** WorkSphere focuses on more personal and face-to-face interaction, prioritizing direct contact and live experience.

## Product Vision, User Story Mapping, and Backlog

### Product Vision and User Story Mapping
- **Visioning**

![image](https://github.com/user-attachments/assets/6be363c5-7eb5-4888-af7d-6117fe45a1ff)

- **Story Mapping**

![image](https://github.com/user-attachments/assets/ebe2cca9-5df9-4954-9207-cd22acf4bbc4)


### Product Backlog

### GitHub
- [WorkSphere - GitHub Repository](https://github.com/osozzz/WorkSphere)

![image](https://github.com/user-attachments/assets/31468014-eb7a-4902-9a69-89311a5ac5c3)


### Azure

![image](https://github.com/user-attachments/assets/f18537c3-c8d8-4bea-8f58-9cee715cef0c)


## Sprint Backlog

### GitHub
- [WorkSphere - GitHub Repository](https://github.com/osozzz/WorkSphere)

![image](https://github.com/user-attachments/assets/2b18537d-5566-4eb9-9f83-5999fab278f5)


### Azure

![image](https://github.com/user-attachments/assets/c53a8f06-b3fc-490c-99c7-994b7567d358)

## Initial Prototypes

![image](https://github.com/user-attachments/assets/a15ad362-afde-43ee-beac-d53b643378f0)

![image](https://github.com/user-attachments/assets/7d91e547-36ab-4840-88e6-2fd95fa9a417)
