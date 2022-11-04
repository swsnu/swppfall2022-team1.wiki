> Rev. 1.0 2022-10-15 - initial version

> Rev. 2.0 2022-11-04 - second version (Markdown)


***

# Abstract
Udong aims to help school club leaders operate their clubs in a more efficient and intuitive manner. Although each student club is unique and concerns a specific matter of interest, we have come to the realization that they share a common set of tasks when it comes to operations. For instance, most clubs have to gather and assemble each student’s schedule in order to organize and schedule regular meetups.In addition, club leaders have to manage enrolled members and keep track of the members participating in each event or meetup. A lot of student clubs are comprised of smaller teams, and each team also requires scheduling and member management. Given these common characteristics, we came to the conclusion that a service focused on operating student clubs was necessary. Thus, our service’s target customers would mainly be the leaders of student clubs. Udong wishes to satisfy school club leaders’ needs by providing a combination of features specifically suited for school clubs, including scheduling events and meetups, grouping members based on events or interest, and an intuitive bulletin board.

***

# Customer
The goal of Udong is to help school club leaders operate their clubs in a more efficient and intuitive manner. Thus, our specific customers would be leaders of all types of school clubs, including performing arts clubs, academic clubs, community service clubs, etc. One key characteristic of school clubs is that they usually consist of smaller groups or teams of a particular interest. For instance, performing arts clubs may have different teams for each song or act they are performing, and academic clubs may have smaller study groups based on what topic they wish to focus on. Our service allows club leaders to effectively deliver announcements to each team or group. Another characteristic of school clubs is that they comprise of events or scheduled meetups. It is the leader’s responsibility to administer and manage these schedules and make sure all members involved are informed as well. Udong provides a mechanism to schedule new events or meetups and manage who is involved by collecting participating members’ schedules. Our service also allows leaders to specifically deliver announcements to members involved in a certain event. Although our service’s initial target is focused on school clubs, our effective event planning and member management system is also well suited for any type of social gathering; in other words, Udong’s general customers include any type of social meeting or event. Udong allows the manager to gather members for a specific event and decide on appropriate meeting times, based on the members’ availability. In conclusion, Udong is a service appropriate for all gatherings, and speaking more specifically, perfectly suitable for school clubs.

***

# Competitive Landscape
Before going into this section, we would like to address common characteristics of school clubs. They are composed of many members, which are often divided into smaller teams or groups based on interest. These members meet up rather regularly, and must decide on meetup times, whether it be a one-time gathering or a fixed meetup. Finally, the leaders (or administrators) of the club must be able to deliver important information through announcements, either to all members or specific groups of members. However, school clubs today use a combination of different services to satisfy the needs of each characteristic, since there is no service that supports all of the characteristics above. Some school clubs use messenger services such as KakaoTalk or Slack for administration and management. Although these services, especially KakaoTalk, are advantageous in the sense that they are popular, or used by many, their main feature is a messaging service. However, school clubs require a bulletin board that only emphasizes important posts. Using messaging services as a bulletin board means that a user must go through all of their chat rooms or channels to find a certain announcement, which is quite inefficient. In addition, Slack and KakaoTalk do not have intuitive scheduling tools that allow leaders to create an event and add specific members to the event. To solve this problem of scheduling events, a lot of school clubs use an easy-to-use service called when2meet. Through this service, users can mark available times on a calendar and leaders are able to assemble a schedule for the event. However, the problem with when2meet is that users must fill out the form every time, even though students usually have fixed schedules. In addition, this service is so light that it provides nothing but scheduling features, so club leaders are unable to deliver certain announcements to members of each event. Other examples of services being used by school clubs include Naver Band, Naver Cafe, and Ajit. Although these provide good outlets for posting and delivering announcements, they still lack the scheduling features provided by when2meet. Therefore, our service, Udong, wishes to satisfy school club leader’s needs by combining the key features of the services above and make them more specifically suitable for school clubs. We provide a combination of scheduling events and meetups, grouping members based on events or interest, and an intuitive bulletin board.

***

# User Interface Requirements
![image](https://user-images.githubusercontent.com/66158942/199981337-1edfafcc-f62f-4f11-9d07-cb25a4c87d45.png)
![image](https://user-images.githubusercontent.com/66158942/199981357-1610efd6-1322-49d9-9e1f-2f3c03c6584c.png)

***

# User Stories
## Sign up
### Feature
Sign up (create an Udong account)
### Actor(s)
Anyone who wants to create a new account for our service
### Preconditions
* The user is not logged in
* The user has a Google account that is not yet connected to Udong
### Trigger(s)
* The user clicks on the “Log in with Google” button in the login & sign up page
### Secnario(s)
1. The user selects a Google account that has not yet been connected to Udong
2. A popup is opened asking whether the user wants to create a new account
3. If the user answers “yes”, a new Udong account is created
   * The user’s name is set to the same name as the Google account and a default profile picture is set
4. The user is redirected to the feed page

### Exception(s)
* If the Google account is already connected to a preexisting Udong account, the user is redirected to the login process
* If the user answers “no” to the popup, the user is redirected to the initial login & sign up page
### Acceptance Test(s)
* Check whether a popup is shown if there is no existing Udong account connected to the selected Google account
* If the user response is “yes”, test whether a new Udong account is created with the appropriate fields and is redirected to the correct page
* If the user response is “no”, test whether the user is redirected to the correct page

## Login
### Feature
Login to Udong
### Actor(s)
Any user who wants to login to Udong
### Preconditions
* The user has an Udong account
* The user is not logged in
### Trigger(s)
* The user clicks on the “Log in with Google” button in the login & sign up page
### Secnario(s)
1. The user selects a Google account that is connected to an Udong account
2. If successfully logged in, the user is redirected to the feed page
### Exception(s)
* If the selected Google account is not connected to an Udong account, the user is redirected to the sign up process
### Acceptance Test(s)
* Test whether the user has been logged in as the correct user
* Test whether the user has been redirected to the appropriate page

## Logout
### Feature
Logout
### Actor(s)
Any user who wants to logout from Udong
### Preconditions
* The user is logged in
### Trigger(s)
* The user clicks on the logout button
### Secnario(s)
1. The user is logged out from Udong and is redirected to the login & sign up page
### Acceptance Test(s)
* Test whether the user has been redirected to the login & sign up page
* While logged out, test whether the user is redirected to the login & sign up page when trying to access any other page

## Register for a school club
### Feature
Register for a school club
### Actor(s)
Any user who wishes to register for a new school club
### Preconditions
* The user is logged in
### Trigger(s)
* The user clicks on the “New school club” button and enters the corresponding unique code
### Secnario(s)
1. The user receives and enters the unique code for the school club they wish to register
2. If the code is correct, they are successfully registered
### Exception(s)
* If the unique code is incorrect or does not exist, an alert message is shown
### Acceptance Test(s)
* Test whether the user has access to the newly registered school club

## Create a new school club
### Feature
Create a new school club
### Actor(s)
Any user who wants to create a new school club
### Preconditions
* The use is logged in
### Trigger(s)
* The user clicks on the “Create” button
### Secnario(s)
1. The user clicks on the “Create” button
2. The user enters the new school club’s name
3. The school club is newly created once the user clicks on the confirm button
### Exception(s)
* If the user clicks on “Cancel” after entering the school club’s name, the school club is not created
### Acceptance Test(s)
* Test whether the newly created club is added to user’s list of school clubs
* Test whether the user can access the newly created club’s page

## Edit my profile
### Feature
Edit my profile
### Actor(s)
Any user who wishes to edit their profile
### Preconditions
* The user is logged in
* The user is inside the my profile page
### Trigger(s)
* The user clicks on the “Edit Profile” button
### Secnario(s)
1. The user edits their profile: name, profile picture, class schedule
2. The changes are applied once the user clicks save
### Exception(s)
* If the name input field is empty, the save button is disabled
### Acceptance Test(s)
* Test whether the user’s name, profile picture, and class schedule are appropriately shown in the my profile page
* Test whether the changes have been applied correctly
* Test whether the save button is disabled if the name input field is empty

## Delete account
### Feature
Delete Udong account
### Actor(s)
Anyone who wishes to delete their Udong account
### Preconditions
* The user has an Udong account
* The user is inside the my profile page
### Trigger(s)
* The user clicks on the “Delete Account” button
### Secnario(s)
1. The user clicks on the “Delete Account” button
2. A popup is shown asking whether the user really wishes to delete their account
   a. If the user clicks yes, the user’s account is deleted and the user is redirected to the login & signup page
   b. If the user clicks no, the popup is dismissed
### Exception(s)
* If a user is currently an admin of any school club, they must assign another member as an admin or delete the school club before deleting their account
### Acceptance Test(s)
* Test whether the pop is shown
* If the user’s response is no, check whether the popup is dismissed and the user remains logged in
* If the user’s response is yes, test whether the user is redirected to the login & signup page
* Test whether the user is unable to login with the deleted account and must created a new account
* Test whether the user is deleted from all of their registered school clubs
* If the user is an admin in any one of their school clubs, test whether the user is unable to delete their account even if their response is yes


## Edit post
### Feature
Edit post
### Actor(s)
An admin user who wants to edit a post
### Preconditions
* The user is logged in
* The user is an admin of this school club
* The user is inside the post detail page
### Trigger(s)
* The user clicks on the “Edit” button inside the post detail page
### Secnario(s)
1. The user clicks on the “Edit” button inside the post detail page
2. The user is redirected to the edit page
3. The user can edit the title, content, tag group, and connected event
4. After the user clicks save, they are redirected to the post’s detail page
### Exception(s)
* The save button is disabled if the title or content is left empty
* If the user attempts to exit the page after having made changes, a confirm popup is shown
### Acceptance Test(s)
* Test whether the “Edit” button is only shown to the admin
* Test whether the edit page shows the post’s original content
* Test whether the save button is disabled if the title or content is left empty
* Test whether the confirm popup is shown when trying to exit the page after having made changes

## Delete post
### Feature
Delete post
### Actor(s)
An admin user who wants to delete a post
### Preconditions
* The user is logged in
* The user is an admin
* The user is inside the post detail page
### Trigger(s)
* The user clicks on the “Delete” button inside the post detail page
### Secnario(s)
1. The user clicks on the “Delete” button inside the post detail page
2. A confirm popup is shown
3. If the user confirms, the post is deleted and the user is redirected to the club’s bulletin board
### Exception(s)
* If the user clicks “cancel” or exits the confirm popup the post is not deleted
### Acceptance Test(s)
* Test whether the “Delete” button is only shown to the admin
* Test whether the confirm popup is shown after clicking delete
* Test whether the post has been deleted
* Test whether the user is redirected appropriately

## Write comment
### Feature
Write comment
### Actor(s)
Any user who wants to write a comment on a post
### Preconditions
* The user is logged in
* The user is an admin or is included in the post’s tag
* The user is inside the post detail page
### Trigger(s)
* The user writes a comment and clicks on the “Create” button
### Secnario(s)
1. The user, who is inside the post detail page, writes a comment and clicks on the “Create” button
2. The user’s comment is shown on the post detail page
3. The comment input field is reset### Exception(s)
### Exception(s)
* The write button is disabled if the comment content is empty
### Acceptance Test(s)
* Test whether the write button is disabled if the comment content is empty
* Test whether the comment is shown after creating
* Test whether the comment input field is reset after creating
 
## Edit comment
### Feature
Edit comment
### Actor(s)
Any user who wants to edit a comment they have written
### Preconditions
* The user is logged in
* The user is the author of the comment
* The user is inside of the post detail page

### Trigger(s)
* The user clicks on the “Edit Comment” button
### Secnario(s)
1. The user clicks on the “Edit Comment” button
2. The comment input field is changed to contain the comment’s original content
3. The user clicks “Save” and the comment is changed
### Exception(s)
* The “Save” button is disabled if the comment is empty
### Acceptance Test(s)
* Test whether the “Save” button is disabled if the comment is empty
* Test whether the comment’s content has changed
* Test whether the the input field is reset after clicking “Save”

## Delete comment
### Feature
Delete comment
### Actor(s)
Any user who wants to delete a comment they have written
### Preconditions
* The user is logged in
* The user is the author of the comment
* The user is inside of the post detail page
### Trigger(s)
* The user clicks on the “Delete Comment” button
### Secnario(s)
1. The user clicks on the “Delete Comment” button
2. The comment is deleted and removed from the page
### Acceptance Test(s)
* Test whether the comment has been removed from the view, even after refreshing the page

## Enroll
### Feature
Enroll in a post’s enrollment
### Actor(s)
Any user who wishes to apply to a certain post’s enrollment
### Preconditions
* The user is logged in
* The user is inside the post detail page
* The post’s type is “enrollment”
* The user is included in the post’s tag
### Trigger(s)
* The user clicks on the “Apply” button in the enrollment post’s detail page
### Secnario(s)
1. The user clicks on the “Apply” button in the enrollment post’s detail page
2. The user is enrolled in the post’s enrollment
### Acceptance Test(s)
* Test whether the enrollment is successful

## Participate in scheduling
### Feature
Participate in scheduling
### Actor(s)
Any user who wishes to participate in a certain post’s scheduling
### Preconditions
* The user is logged in
* The user is inside the post detail page
* The post’s type is “scheduling”
* The user is included in the post’s tag
### Trigger(s)
* The user clicks on the “Participate” button in the scheduling post’s detail page
### Secnario(s)
1. The user clicks on the “Participate” button in the scheduling post’s detail page
2. The user marks available times on the calendar
   a. The user can automatically mark their fixed schedule (saved in their profile) if they click on the “Bring schedule” button
3. The user submits their schedule
### Acceptance Test(s)
* Test whether the user’s fixed schedule is automatically marked when clicking the “Bring schedule” button
● Test whether the user’s schedule is successfully submitted

## View enrollment status
### Feature
View enrollment status
### Actor(s)
Any user who wishes to view the current status of a post’s enrollment
### Preconditions
* The user is logged in
* The user is inside the post detail page
* The post’s type is “enrollment”
* The user is included in the post’s tag
### Trigger(s)
* The user clicks on the “View Status” button in the enrollment post’s detail page
### Secnario(s)
1. The user clicks on the “View Status” button in the enrollment post’s detail page
2. A list of members who have enrolled is shown
### Acceptance Test(s)
* Test whether the correct member list is shown

## View scheduling status
### Feature
View scheduling status
### Actor(s)
Any user who wishes to view the current status of a post’s scheduling
### Preconditions
* The user is logged in
* The user is inside the post detail page
* The post’s type is “scheduling”
* The user is included in the post’s tag
### Trigger(s)
* The user clicks on the “View Status” button in the scheduling post’s detail page
### Secnario(s)
1. The user clicks on the “View Status” button in the scheduling post’s detail page
2. A calendar with all participating users’ available times is shown
3. A list of members who have not participated is shown
### Acceptance Test(s)
* Test whether the correct calendar is shown
* Test whether the correct list of members who have not participated is shown


## Close enrollment
### Feature
Close enrollment
### Actor(s)
Any user who wants to close an enrollment post they have written
### Preconditions
* The user is logged in
* The user is an admin
* The user is inside the post detail page
* The post’s type is “enrollment”
### Trigger(s)
* The user clicks on the “Close Enrollment” button in the enrollment post’s detail page
### Secnario(s)
#### Senario 1
1. The user clicks on the “Close Enrollment” button in the enrollment post’s detail page
2. The popup asks whether the user wishes to create a new tag with the current enrolled members
3. The user chooses to create a new tag and the user must input the new tag’s name
4. The post’s enrollment is closed
#### Senario 2
1. The user clicks on the “Close Enrollment” button in the enrollment post’s detail page
2. The popup asks whether the user wishes to create a new tag with the current enrolled members
3. The user does not choose to create a new tag
4. The post’s enrollment is closed
### Acceptance Test(s)
* Test whether the popup is show correctly
* Test whether the tag is created with the appropriate members
* Test whether the enrollment is closed

## Close scheduling
### Feature
Close scheduling
### Actor(s)
Any user who wants to close a scheduling post they have written
### Preconditions
* The user is logged in
* The user is an admin
* The user is inside the post detail page
* The post’s type is “scheduling”
### Trigger(s)
* The user clicks on the “Close Scheduling” button in the enrollment post’s detail page
### Secnario(s)
1. The user clicks on the “Close Scheduling” button in the enrollment post’s detail page
2. The user chooses the times they would like to fix
3. The user chooses whether they want to create a new tag with the participated members
4. The scheduling post is closed
### Acceptance Test(s)
* Test whether the fixed times are set
* Test whether a tag is created (if the user chooses to)
* Test whether the post is closed

## Create post
### Feature
Create post
### Actor(s)
Any user who wants to create a post
### Preconditions
* The user is logged in
* The user is an admin
* The user is inside a school club’s bulletin board
### Trigger(s)
* The user clicks on the “Create New Post” inside the school club’s bulletin board page
### Secnario(s)
1. The user clicks on the “Create New Post” inside the school club’s bulletin board page
2. The user is redirected to the create post page
3. The user chooses the post type: announcement, enrollment, scheduling
4. The user fills in the post’s title, content, tag group, and connected event
5. The user clicks submit
### Exception(s)
* The user cannot submit the post if the title or content is empty
### Acceptance Test(s)
* Test whether the “Create New Post” button is only shown to admins
* Test whether the user cannot submit the post if the title or content is empty
* Test whether the post is created successfully

## Create event
### Feature
Create event
### Actor(s)
Any user who wants to create a new event
### Preconditions
* The user is logged in
* The user is an admin
* The user is inside the club’s “Events” tab
### Trigger(s)
* The user clicks on the “Create Event” button
### Secnario(s)
1. The user clicks on the “Create Event” button
2. The user is redirected to the create event page
3. The user inputs the event’s name, description, and time period
4. The user clicks “Save” to create the event
### Exception(s)
* The user cannot create an event if the title input field is empty
### Acceptance Test(s)
* Test whether the create button is only shown to admins
* Test whether the user cannot create an event if the title input field is empty
* Test whether an event is created with the correct fields and displayed in the “Events” tab of the corresponding school club

## View event detail
### Feature
View event detail
### Actor(s)
Anyone who wishes to view an event’s details
### Preconditions
* The user is logged in
### Trigger(s)
* The user clicks on a particular event from the calendar inside the “Events” tab
* The user clicks on the connected event from a certain post
Scenario(s)
### Secnario(s)
#### Secnario 1
1. The user clicks on a particular event from the calendar inside the “Events” tab
2. The user is redirected to the event’s detail page
3. The event’s details and related posts are displayed
#### Scenario 2
1. The user clicks on the connected event from a certain post
2. The user is redirected to the event’s detail page
3. The event’s details and related posts are displayed
### Exception(s)
If the event does not exist, the user is not redirected and remains on the original page
### Acceptance Test(s)
* Test whether the user is redirected to the correct event detail page
* Test whether the event’s details and connected posts are displayed correctly

## Edit event
### Feature
Edit event
### Actor(s)
Any user who wants to edit an event
### Preconditions
* The user is logged in
* The user is an admin
### Trigger(s)
* The user clicks on the “Edit Event” button in the event detail page
### Secnario(s)
1. The user clicks on the “Edit Event” button in the event detail page
2. The user edits the event’s name, dates, etc.
3. If the user attempts to exit, a confirm popup is shown informing the user that changes will not be applied
4. The user clicks the “Save” button to apply changes
### Exception(s)
* The “Save” button is disabled if the name is left empty
* The changes are not applied if the user does not click save
Acceptance Test(s)
### Acceptance Test(s)
* Test whether the fields edited have been applied

## Delete event
### Feature
Delete event
### Actor(s)
Any user who wants to delete an event
### Preconditions
* The user is logged in
* The user is an admin
### Trigger(s)
* The user clicks on the “Delete Event” button in the event detail page
### Secnario(s)
#### Scenario 1
1. The user clicks on the “Delete Event” button in the event detail page
2. A confirm popup is shown asking whether they really want to delete this event
3. The user responds yes and the event is deleted
#### Scenario 2
1. The user clicks on the “Delete Event” button in the event detail page
2. A confirm popup is shown asking whether they really want to delete this event
3. The user responds no and the event is not deleted
### Acceptance Test(s)
* Test whether the event is deleted after the user clicks “yes” in the confirm popup
* Test whether the event remains after the user clicks “no” in the confirm popup


## View tags
### Feature
View tags
### Actor(s)
Any user who wants to see the list of tags for a certain school club
### Preconditions
* The user is logged in
### Trigger(s)
* The user clicks on the “Tags” tab inside a school club’s page
### Secnario(s)
#### Scenario 1
1. The user clicks on the “Tags” tab inside a school club’s page
2. If the user is an admin, a list of all tags is shown
3. If the user clicks on a tag, a list of the members in the tag are shown
#### Scenario 2
1. The user clicks on the “Tags” tab inside a school club’s page
2. If the user is not an admin, only a list of tags in which the user is included is shown
3. If the user clicks on a tag, a list of the members in the tag are shown
### Acceptance Test(s)
* Test whether the appropriate tags are shown depending on whether the user is an admin or not
* Test whether the correct member list for each tag is shown

## Create tag
### Feature
Create tag
### Actor(s)
Any user who wishes to create a new tag
### Preconditions
* The user is logged in
* The user is an admin
### Trigger(s)
* The user clicks on the “Create New Tag” button inside the “Tags” tab
### Secnario(s)
1. The user clicks on the “Create New Tag” button inside the “Tags” tab
2. A popup is shown with a space for filling in the tag’s name and a member list to select from
3. The user clicks on the confirm button to create the tag and the tag is created
### Exception(s)
* If no members have been selected, a tag cannot be created.
* If the tag name is empty or already exists, a tag cannot be created
### Acceptance Test(s)
* Test whether the tag has been created successfully

## Delete tag
### Feature
Delete tag
### Actor(s)
Any user who wants to delete a tag
### Preconditions
* The user is logged in
* The user is an admin
### Trigger(s)
* The user clicks on the “Delete” button for the corresponding tag inside the “Tags” tab
### Secnario(s)
1. The user clicks on the “Delete” button for the corresponding tag inside the “Tags” tab
2. A confirm popup is shown asking the user whether they really want to delete the tag
3. The user clicks yes and the tag is deleted
### Exception(s)
* If the user clicks no, the tag is not deleted
### Acceptance Test(s)
* Test whether the tag is deleted if the user clicks yes
* Test whether the tag remains safe is the user clicks no

## Edit tag
### Feature
Edit tag
### Actor(s)
Any user who wants to edit a tag
### Preconditions
* The user is logged in
* The user is an admin
### Trigger(s)
* The user clicks on the “Edit” button for the corresponding tag inside the “Tags” tab
### Secnario(s)
1. The user clicks on the “Edit” button for the corresponding tag inside the “Tags” tab
2. A popup is shown allowing the user to edit the tag’s name and members
3. The user clicks confirm and the tag is deleted
### Exception(s)
* The user cannot apply the changes if the name is empty or already exists
* The user cannot apply the changes if there are no members
### Acceptance Test(s)
* Test whether the tag has been edited appropriately

## Edit school club
### Feature
Edit school club
### Actor(s)
User who wishes to edit the school club’s information
### Preconditions
* The user is logged in
* The user is an admin
* The user if inside the “Settings” tab of the school club’s page
### Trigger(s)
* The user clicks on the “Edit” button inside the “Settings” tab of the school club’s page
### Secnario(s)
1. The user clicks on the “Edit” button inside the “Settings” tab of the school club’s page
2. The user can edit the school club’s name
3. If the user attempts to exit without saving, a confirm modal is shown informing
the user that changes may not be applied
4. The user clicks save to apply changes
### Exception(s)
* If the name is left empty, the save button is disabled
### Acceptance Test(s)
* Test whether the name has been changed after saving
* Test whether the name remains the same after exiting without saving

## Delete member
### Feature
Delete member
### Actor(s)
User who wants to remove a member from the school club
### Preconditions
* The user is logged in
* The user is an admin
* The user if inside the “Settings” tab of the school club’s page
### Trigger(s)
* The user clicks on the “Delete” button for the corresponding member inside the “Settings” tab of the school club’s page
### Secnario(s)
1. The user clicks on the “Delete” button for the corresponding member inside the “Settings” tab of the school club’s page
2. A confirm modal is shown asking whether the user really wants to delete the member
3. The member is deleted if the user responds with “yes”
### Exception(s)
* If the user responds with “no”, no changes are made
### Acceptance Test(s)
* Test whether the member is removed from the list
* Test whether the corresponding member can no longer access the school club page, and the school club is removed from that member’s school clubs list
* Test whether if the user responds with “no”, no changes are made


## Manage roles
### Feature
Manage roles
### Actor(s)
User who wants to manage the roles of the members in a certain school club
### Preconditions
* The user is logged in
* The user is an admin
* The user if inside the “Settings” tab of the school club’s page
### Trigger(s)
* The user clicks on the “Role” dropdown for the corresponding member inside the “Settings” tab of the school club’s page
### Secnario(s)
1. The user clicks on the “Role” dropdown for the corresponding member inside the “Settings” tab of the school club’s page
2. The user clicks on the role they wish to assign to the member (regular member or admin)
3. If a new role is set, a confirm popup is shown
4. The member’s role is changed if the user responds with “yes”
### Exception(s)
* If there is only one admin, the user is not able to remove that member’s admin role
### Acceptance Test(s)
* Test whether a newly appointed admin can perform all admin activities
* Test whether a removing an admin role and setting the role as a regular member
disables the member to perform admin activities
* Test whether if there is only one admin, the user is not able to remove that member’s admin role


## Withdraw from school club
### Feature
Withdraw from school club
### Actor(s)
User who wants to withdraw from school club
### Preconditions
* The user is logged in
* The user if inside the “Settings” tab of the school club’s page
### Trigger(s)
* The user clicks on the “Withdraw” button inside the “Settings” tab of the school club’s page
### Secnario(s)
1. The user clicks on the “Withdraw” button inside the “Settings” tab of the school club’s page
2. A confirm popup is shown asking whether they really want to withdraw
   a. If they click yes, they are no longer a member
   b. If they click no, no changes are made
### Exception(s)
* If the user is the only admin left, they are unable to withdraw
### Acceptance Test(s)
* Test if when a user clicks no, no changes are made
* Test if when they click yes, they are no longer a member
* Test whether they are unable to access the school club’s page after withdrawal
* Test whether they are unable to see any corresponding posts after withdrawal
* Test whether they are unable to see the school club in the school club list after
withdrawal
* Test whether they are unable to withdraw if they are the only admin left


## Delete school club
### Feature
Delete school club
### Actor(s)
User who wishes to delete a school club
### Preconditions
* The user is logged in
* The user is an admin
* The user if inside the “Settings” tab of the school club’s page
### Trigger(s)
* The user clicks on the “Delete School Club” button inside the “Settings” tab of the school club’s page
### Secnario(s)
1. The user clicks on the “Delete School Club” button inside the “Settings” tab of the school club’s page
2. A popup is shown asking whether they really want to delete
3. The club is deleted after they input the club’s name
### Acceptance Test(s)
* Test whether the popup shows up
* Test whether the club is not deleted if the name is input incorrectly
* Test whether the club is deleted successfully if the name is input correctly
   * Test whether all posts have been deleted
   * Test whether the school club’s page cannot be accessed
   * Test whether the school club is removed from all members’ school club list