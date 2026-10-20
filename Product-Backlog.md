## Backlog Summary

**66 user stories** from the [project description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html). Each story has one github issue. **32 stories** are planned for project part 3.  

Story points used the Fibonacci sequence(1,2,3,5,8,...) as a measure of effort required considering the perceived complexity of the acceptance criteria. Stories which required a simple feature such as searching or entering information had the lowest story points. Stories using technologies we have never used before such as notifications had the highest story points. Risk level was determined by the whether there is any unknown technology or potential to break the database if the feature does not work properly. The stories assigned for the halfway point were determined by which features are essential for the core functionality of the app. We intend for the app to be able to have core functionality working such as browsing campsites, going through the whole lottery process and booking campsites. 

## Story Point Estimate

| Points | Meaning |
| --- | ----|
| 1 | no unknowns, few minutes to hours|
| 2 | few hours but less than a day |
| 3 | about one day |
| 5 | a few days but less than a week |
| 8 | more than a week |

Risk is estimated based on the skills and knowledge of the assigned team members for a task. Risk is assigned high when there is little pre-existing knowledge across the team members for implementing that task or the requirement is vague and needs interpretation. Risk is medium when any data interacts with external services such as Firestore or the number of steps for some task is long or hard to test. Risk is low when the task is mostly to show data on a screen.

## Project Board

[https://github.com/orgs/CMPUT301F26Atomic/projects/5](https://github.com/orgs/CMPUT301F26Atomic/projects/5)

## User stories

### Camper

| US | Story | Points | Risk | Halfway | Issue |
| -- | ----- | ------ | ---- | ------- | ----- |
| 01.01.01 | As an entrant, I want to search for campsites. | 1 | low | yes | #1 |
| 01.01.02 | As an entrant, I want to filter campsites by location, date, and number of guests. | 2 | low | yes | #2 |
| 01.01.03 | As an entrant, I want to see a list of campsites based on my filters. | 2 | low | yes | #3 |
| 01.01.04 | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | 1 | low | yes | #4 |
| 01.01.05 | As an entrant, I want to see details of a campsite. | 1 | low | yes | #5 |
| 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | medium | yes | #6 |
| 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | 2 | medium | yes | #7 |
| 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | 1 | medium | yes | #8 |
| 01.03.01 | As an entrant, I want to receive a notification when I win the campsite lottery. | 3 | medium | no | #9 |
| 01.03.02 | As an entrant, I want to receive a notification when I lose the campsite lottery. | 3 | medium | no | #10 |
| 01.04.01 | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | 2 | medium | yes | #11 |
| 01.04.02 | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | 5 | high | yes | #12 |
| 01.04.03 | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | 2 | low | yes | #13 | 
| 01.05.01 | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | low | no | #14 |
| 01.05.02 | As an entrant, I want to receive reservation by notification or downloadable CSV. | 2 | low | no | #15 |
| 01.06.01 | As an entrant, I want to view a list of my active reservations. | 2 | low | yes | #16 |
| 01.06.02 | As an entrant, I want to view a list of my past reservations. | 3 | low | no | #17 |
| 01.07.01 | As an entrant, I want to cancel my campsite reservation. | 5 | medium | yes | #18 |
| 01.07.02 | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | 2 | low | no | #19 |
| 01.07.03 | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | 1 | low | yes | #20 |
| 01.08.01 | As an entrant, I want to delete my profile. | 1 | medium | yes | #21 |
| 01.09.01 | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | 5 | high | no | #22 |
| 01.10.01 | As an entrant, I want to opt out of receiving notifications. | 2 | low | no | #23 |
| 01.11.01 | As an entrant, I want to see the app policy and guidelines. | 1 | low | yes | #24 |
| 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | 3 | low | no | #25 |
| 01.13.01 | As an entrant, I want to give a rating for a campsite. | 2 | low | no | #26 |

### Campsite owner

| US | Story | Points | Risk | Halfway | Issue |
| -- | ----- | ------ | ---- | ------- | ----- |
| 02.01.01 | As a campsite owner, I want to register my campsite with the app. | 3 | low | yes | #27 |
| 02.01.02 | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | 5 | medium | yes | #28 |
| 02.01.03 | As a campsite owner, I want to update details about my campsite. | 2 | low | yes | #29 |
| 02.01.04 | As a campsite owner, I want to view details of my campsite. | 1 | low | yes | #30 |
| 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 3 | medium | no | #31 |
| 02.03.01 | As a campsite owner, I want to view a list of my campsites. | 1 | low | yes | #32 |
| 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 3 | medium | yes | #33 |
| 02.04.02 | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | 3 | medium | no | #34 |
| 02.04.03 | As a campsite owner, I want to set a registration period. | 1 | low | yes | #35 |
| 02.04.04 | As a campsite owner, I want to set a booking period. | 1 | low | yes | #36 |
| 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | 1 | low | yes | #37 |
| 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | 2 | medium | yes | #38 |
| 02.04.07 | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | 2 | medium | no | #39 | 
| 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 5 | high | yes | #40 |
| 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | 2 | low | yes | #41 | 
| 02.07.01 | As a campsite owner, I want to view a list of active reservations. | 1 | low | yes | #42 |
| 02.07.02  | As a campsite owner, I want to view a list of past reservations. | 2 | low | no | #43 |
| 02.07.03 | As a campsite owner, I want to view a list of cancelled reservations. | 2 | low | no | #44 | 
| 02.08.01 | As a campsite owner, I want to reject a reservation. | 3 | medium | no | #45 |
| 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 1 | low | yes | #46 |
| 02.10.01 | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | 3 | medium | no | #47 |
| 02.10.02 | As a campsite owner, I want to view a list of all notifications I have sent. | 2 | low | no | #48 | 
| 02.11.01 | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 2 | low | no | #49 |
| 02.12.01 | As a campsite owner, I want to message a user who is reserving my campsite. | 8 | medium | no | #50 |

### Admin

| US | Story | Points | Risk | Halfway | Issue |
| -- | ----- | ------ | ---- | ------- | ----- |
| 03.01.01 | As an admin, I want to remove registered campsites. | 2 | medium | no | #51 |
| 03.02.01 | As an admin, I want to remove profiles. | 2 | medium | no | #52 |
| 03.03.01 | As an admin, I want to remove images. | 2 | medium | no | #53 |
| 03.04.01 | As an admin, I want to browse campsites. | 1 | low | yes | #54 |
| 03.05.01 | As an admin, I want to browse profiles. | 1 | low | yes | #55 |
| 03.06.01 | As an admin, I want to browse uploaded images so I can remove them if necessary. | 3 | medium | no | #56 |
| 03.07.01 | As an admin, I want to remove campsite owners that violate app policy. | 2 | medium | no | #57 |
| 03.08.01 | As an admin, I want to review logs of all notifications. | 3 | medium | no | #58 |
| 03.11.01 | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | 5 | high | no | #59 |
| 03.12.01 | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 3 | medium | no | #60 |

## Preparation tasks

| Issue | Task | 
| ----- | ---- |
| #61 | Write product backlog summary page |
| #62 | Create one issue per user story | 
| #63 | Write CRC cards |
| #64 | UI mockups |
| #65 | Story boards |
| #66 | Set up wiki |