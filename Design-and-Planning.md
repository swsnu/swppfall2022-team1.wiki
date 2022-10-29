# Udong

# Design and Planning Document

> Version 1.0 2022-10-29 - initial version
> 

# Members

- You Been Lee (이유빈) 2019-17327
- Donghyun Koh (고동현) 2020-12119
- Jiyeon Park (박지연) 2020-16278
- Yujin Im (임유진) 2020-11816

# System Architecture

## MVC

![%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%82%E1%85%B3%E1%86%AB%20%E1%84%83%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%8B%E1%85%A5%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%86%B7.drawio%20(3).png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/781448a7-b369-4176-8ed0-280a1fb079f2/E1848CE185A6E18486E185A9E186A820E1848BE185A5E186B9E18482E185B3E186AB20E18483E185A1E1848BE185B5E1848BE185A5E18480E185B3E18485E185A2E186B7.drawio20(3).png)

---

## Backend E-R Model

![%EC%A0%9C%EB%AA%A9%20%EC%97%86%EB%8A%94%20%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8.drawio%20(2).png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/572651cf-441c-4364-b7f4-63b9113c7021/ECA09CEBAAA920EC9786EB8A9420EB8BA4EC9DB4EC96B4EAB7B8EB9EA8.drawio20(2).png)

---

## Backend Schema

![Udong.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/78d4cd68-c2e7-4310-bb6b-86d44f2ddf4d/Udong.png)

---

## Frontend View Design

### **View**

피그마 링크: [[https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/우동-(Udong)?node-id=0%3A1](https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/%EC%9A%B0%EB%8F%99-(Udong)?node-id=0%3A1)](https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/%EC%9A%B0%EB%8F%99-(Udong)?node-id=0%3A1)

<aside>
🔍 Zoomed OUT

</aside>

![Screen Shot 2022-10-29 at 3.48.59 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0d10fafb-9ac4-45ff-aa4c-a1ab71811de9/Screen_Shot_2022-10-29_at_3.48.59_PM.png)

<aside>
🔎 Zoomed IN

</aside>

![Screen Shot 2022-10-29 at 3.54.36 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a85e5517-ad65-4415-9487-2627065f6e6e/Screen_Shot_2022-10-29_at_3.54.36_PM.png)

![Screen Shot 2022-10-29 at 3.54.44 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/19997914-b0c6-427b-b6ee-e388e44500fe/Screen_Shot_2022-10-29_at_3.54.44_PM.png)

![Screen Shot 2022-10-29 at 3.59.28 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/017a9f2b-7a49-4895-82ff-bc822717c35d/Screen_Shot_2022-10-29_at_3.59.28_PM.png)

![Screen Shot 2022-10-29 at 3.59.46 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cd10a889-9eed-438e-b14c-39fbea5514b2/Screen_Shot_2022-10-29_at_3.59.46_PM.png)

![Screen Shot 2022-10-29 at 4.00.11 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6b8e41ea-5907-4180-9f07-6195591c7999/Screen_Shot_2022-10-29_at_4.00.11_PM.png)

![Screen Shot 2022-10-29 at 4.00.19 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/59a4492a-7ba2-44db-b348-f71a98372e33/Screen_Shot_2022-10-29_at_4.00.19_PM.png)

![Screen Shot 2022-10-29 at 4.01.59 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80b2d321-0190-4ec9-b7ee-49aa564e39fe/Screen_Shot_2022-10-29_at_4.01.59_PM.png)

![Screen Shot 2022-10-29 at 4.02.06 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c2287cd4-09cf-47d4-be0c-212c5786d874/Screen_Shot_2022-10-29_at_4.02.06_PM.png)

![Screen Shot 2022-10-29 at 4.02.16 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/65e6a756-4e86-48c0-8df5-12105d739939/Screen_Shot_2022-10-29_at_4.02.16_PM.png)

![Screen Shot 2022-10-29 at 4.02.22 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/76e1b8f5-0309-43aa-9b17-aa111a0d0d8c/Screen_Shot_2022-10-29_at_4.02.22_PM.png)

### **************************Page Description**************************

1. Login Page (`/login`)
- Sign up (new user) or login (existing user)
- Login with Google account
- If already logged in, redirect to Feed Page

1. Feed Page (`/?tab=feed`)
- This page shows all posts a certain user can see. This includes posts from the user’s clubs which have at least one tag in which the user is included.
- Orderd by most recently posted
- Each post contains information about:
    - Club name
    - Event name
    - Tags
    - Title
    - Status (EX: closed / open)
    - Time created
- If the user clicks on a post, the user is redirected to the Post Detail Page

1. Mydong Page (`/?tab=mydong`)
- This page shows all of the user’s clubs
- If the user clicks on the plus button, they are given two choices:
    - Sign up for an existing club: the user must input an access code
    - Create new club: the user must input a name for the club

1. My Page (`/mypage`)
- The user can view and edit their own profile
- Contains:
    - Profile image
    - Name
    - Google account
    - Fixed schedule
    - Delete account button
- The user can add/edit their fixed schedule through a popup
    - The popup shows a schedule table, in which they can drag to select time spans

1. Club Post Board (`/club/:clubid?tab=board`)
- The user is able to view the club’s posts
    - They can only view posts which have a tag in which the user is included in
- Contains a search bar to search for posts
- Similar layout to that of the Feed Page
- If the user is an admin, the create post button is shown
    - If clicked, a popup is shown asking to choose the post type (enrollment, scheduling, regular)
    - They are then redirected to the Post Create Page

1. Post Detail Page  (`/club/:clubid/post/:postid`)
- Contains:
    - Title
    - Events
    - Tags
    - Content
    - Author
    - Created at (time)
    - Comments
- If the user clicks on an event, they are redirected to the Event Detail Page
- If the user clicks on a tag, they are redirected to the Tag Detail Page
- A user can write new comments and edit comments they have written
- If the user is an admin, they can edit or delete the post
- If the post is of type Enrollment, the following buttons are showed
    - “View Status”:
        - If clicked, a popup with participating members is shown
            - The popup contains a search bar to search for users
    - “Enroll”:
        - If the user is already enrolled, “Cancel Enroll” is shown
    - “Close”:
        - This button is only shown if the user is an admin
        - If clicked, a popup is shown asking if they wish to create a new tag including the enrolled members
- If the post is of type Scheduling, the following buttons are shown:
    - “View Status”:
        - If clicked, the user is redirected to the Scheduling Status Page
    - “Submit Schedule”:
        - The user can fill in their schedule by dragging and clicking on the schdule time table
        - If clicked, the marked times are submitted
    - “Close”:
        - This button is only shown if the user is an admin
        - If clicked, the user is redirected to the Scheduilng Close Page

1. Scheduling Status Page (`/club/:clubid/post/:postid/status`)
- This page shows a schedule time table
    - If a user has selected a certain time, the corresponding cell is colored
        - The more users, the darker the color
    - If the mouse is hovered over a certain time cell, a list of members who have selected the corresponding time is shown
- A list of members who have not yet participated is shown

1. Close Scheduling Page (`/club/:clubid/post/:postid/close`)
- This page shows a schedule time table
    - If a user has selected a certain time, the corresponding cell is colored
        - The more users, the darker the color
    - If the mouse is hovered over a certain time cell, a list of members who have selected the corresponding time is shown
    - The user can click and drag to select final times
- A list of top recommended final times is shown
- After the final times, the user can choose to create a tag including participating members

1. Post Create Page (`/club/:clubid/post/create`)
- The user can input the post’s title, content, events, and tags
    - The content’s font, style, and format can be edited
    - The user can choose existing events of the club
    - A default tag including all members is initially set, which can be replaced
- If the post is of type “Scheduling”, the user must input candidate time and dates
    - They can choose between “Days of the Week” or “Specific Dates”
        - “Days of the Week”: the user selects days of the week between Monday ~ Sunday
        - “Specific Dates”: a calendar is shown and the user is able to click on specific dates
    - The user can set start time and end times
        - 30-minute time intervals

1. Post Edit Page (`/club/:clubid/post/:postid/edit`)
- Similar to Post  Create Page
- An admin user is able to edit an existing post
- If the user clicks save, the changes are saved and they are redirected to the Post Detail Page

1. Event Calendar Page (`/club/:clubid?tab=event&view=calendar`)
- The user is able to see the events marked on a calendar
- There is a separate list of events for those that do not have set date
- When an event is clicked, the user is redirected to the Event Detail Page
- If the user is an admin, the “Create Event” button is shown
    - If clicked, the user is redirected to the Event Create Page

1. Event List Page (`/club/:clubid?tab=event&view=list`)
- The user is able to see a list of the club’s event
    - Ordered by most recent
- When an event is clicked, the user is redirected to the Event Detail Page
- If the user is an admin, the “Create Event” button is shown
    - If clicked, the user is redirected to the Event Create Page

1. Event Detail Page (`/club/:clubid/event/:eventid`)
- This page contains:
    - Name
    - Time & date
    - Related posts
- If the user clicks on a post, they are redirected to the Post Detail Page

1. Event Create Page (`/club/:clubid/event/create`)
- The user must input the event’s name & time/date
- The time/date can be set through “Days of the Week” or “Specific Dates”
    - The user may choose to not set a time/date
- If the user clicks save, a new event is created and they are redirected to the Event Detail Page

1. Event Edit Page (`/club/:clubid/event/:eventid/edit`)
- Similar to the Event Create Page
- The original event’s information is fills up the input field contents by default
- If the user clicks save, all changes are saved and they are redirected to the Event Detail Page

1. Tag List Page (`/club/:clubid?tab=tag`)
- This page shows a list of all tags of a certain club
    - If the user is included in the tag, the background color is blue
    - Else, the background color is gray
- If the user clicks on a tag, a popup is shown with the tag’s detailed information
    - The popup shows a list of members included in the tag, along with a search bar
- If the user is an admin, the “Edit” and “Delete” buttons are shown
    - “Edit”:
        - Change tag name
        - Remove or add members
    - “Delete”:
        - Delete the tag

1. Club Info Page (`/club/:clubid?tab=info`)
- On the left, the club’s name, picture, access code, and “Leave”/”Delete” button are shown
    - If the user is an admin:
        - They can edit the name and picture
        - They can create a new access code
        - The “Delete” button is shown
    - If the user is a regular member:
        - The “Leave” button is shown
- On the right, a list of the club’s members is shown
    - Has a search bar to search for members
    - Members with the admin role are marked
    - If the user is an admin
        - They can remove regular members from the club
        - They can assign new roles to members

---

## Controller Design

![KakaoTalk_Photo_2022-10-29-17-02-06.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7653d11f-8599-491d-8309-b7f966751aec/KakaoTalk_Photo_2022-10-29-17-02-06.png)

---

# Design Details

## Frontend Components

******************Components******************

![IMG_0378.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f6fec476-8395-4c2f-9593-9ad08c733a76/IMG_0378.jpg)

![IMG_0379.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f90c73ff-9383-4984-9cc0-3b9d32b41bcf/IMG_0379.jpg)

****************Services****************

![IMG_0381.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/58a01122-78b9-4768-bbb6-0733f9ba2a3e/IMG_0381.jpg)

---

## Frontend Algorithms

<aside>
🎨 **Components**

</aside>

### login

- **onClickGoogleLogin()**: the user is directed to the Google Login process
    - If the user already has an account, the sign_in API is called
    - Else, the sign_up API is called and a new account is created

### home tabs

- ****************************onClickFeedTab():**************************** the user is redirected to the “Feed” tab using query params
- ******************onClickMyDongTab():****************** the user is redirected to the “My Dong” using query params

### my dong

- **************************onClickAdd():************************** a popup is shown giving the user the option to add a new or existing club
- **onClickClub():** the user is redirected to the club page (with the default tab set as “Board”) and the get_club API is called
- **************************onClickSignUp():************************** the user can add an existing club by calling the register_new_club API
- ****************************onClickCreate():**************************** the user can add a new club by calling the add_club API

### feed

- ******onClickPost():****** the user can go to a post’s detail page through the get_post API

### header

- ********************************onClickLogout():******************************** the user can logout of the service through the logout API
- **************************************onClickMyProfile():************************************** the user is redirected to their profile page

### my page

- ****************************************onClickDeleteAccount():**************************************** the user’s account is permanently deleted through the delete_account API
- ********onClickAddMySchedule():******** the user can register their own schedule my dragging available times
- ********************************************onClickSaveSchedule():******************************************** the user’s schedule is saved through the save_schedule API

### club tabs

- ************************************onClickBoardTab():************************************ the user is redirected to the club’s “Board” tab using query params
- ************************************onClickEventTab():************************************ the user is redirected to the club’s “Event” tab using query params
- ********************************onClickTagTab():******************************** the user is redirected to the club’s “Tag” tab using query params
- **********************************onClickInfoTab():********************************** the user is redirected to the  club’s “Info” tab using query params

### club  board post

- ****************************onClickPost():**************************** the user is redirected to the post detail page, and the get_post API is called
- ******************************onClickWrite():****************************** the user is redirected to the post create page, and the create_post API is called

### post detail

- ************************************onClickViewStatus():************************************ the user can view the post’s status
    - If the post is an enrollment post, a popup with a list of participating members is shown
    - If the post is a scheduling post, the user is redirected to the scheduling status page and the get_scheduling_status API is called
- ********************************onClickEnroll():******************************** the user can participate in the enrollment post and the participate_in_enrollment API is called
- ******onClickSubmitSchedule():****** the user can participate in the scheduling post and the participate_in_scheduling API is called
- ****************************onClickEdit():**************************** the user can edit the post and the edit_post API is called
- ****************************onClickDelete():**************************** the user can delete the post and the delete_post API is called
- ****************************onClickClose():**************************** the user can finalize the post
    - If the post is type enrollement, the close_enrollment API is called

### scheduling status

- **************************************onClickSchedule():************************************** the user can view the members that have participated in each time slot

### scheduling close

- ********************************************onClickScheduleTime():******************************************** the user can view the members that have participated in the selected time slot
- ******************************onClickClose():****************************** the user can finalize the post and the close_scheduling API is called

### post create/edit

- ********************************onClickAddTag():******************************** the user can add a tag to assign to the post and the get_tags API is called
- **************************************onClickAddEvent():************************************** the user can add a tag to assign to the post and the get_events API is called
- ****************************onClickSave():****************************
    - If in create mode, the user can create a new post and the create_post API is called
    - If in edit mode, the user can edit an existing post and the edit_post API is called

### post detail comment

- ********************************************onClickWriteComment():******************************************** the user can write a new comment and the create_comment API is called
- ******************************************onClickEditComment():******************************************  the user can edit a comment and the edit_comment API is called
- **************onClickDeleteComment():************** the user can delete a comment and the delete_comment API is called

### event calendar

- ****************onClickCreate()****************: the user  is redirected to the create event page

### event list

- ****************onClickCreate()****************: the user  is redirected to the create event page
- ******************************onClickEvent():****************************** the user is redirected to the event’s detail page and the get_event API is called

### event detail

- **************************onClickEdit():************************** the user is redirected to the event edit page
- **************************onClickDelete():************************** the user can edit an event and the edit_event API is called
- ****************************onClickPost():**************************** the user can click on the event’s related post, is redirected to the post’s detali page, and the get_post API is called

### event create/edit

- **************************onClickSave():**************************
    - If in create mode, the user can create a new event and the create_event API is called
    - If in edit mode, the user can edit an event and the edit_event API is called

### tags

- **************************onClickAdd():************************** the user create a new tag and the add_tag API is called
- ********************************onClickSearch():******************************** the get_tags API is called and the user can search a tag from the given list
- ****************************onClickEdit():**************************** the tag’s edit popup is shown
- ********************************onClickDelete():******************************** the user can delete a tag and the delete_tag API is called

### tag detail

- **************onClickRemove():************** the user can edit a tag’s user list
- ******************************onClickSave():****************************** the edit_tag API is called

### club info

- ******************************onClickLeave():****************************** the user can leave the club and the leave_club API is called
- ********************onClickDelete():******************** if the user is an admin, they  can delete the club and the delete_club API is called
- ************************onClickMember():************************ the user is reidrected to the user profile page

### ************************user profile************************

- ****************************************onClickAssignRole():**************************************** the user can assign a new role (admin / regular member) to a member and the assign_role API is called
- **onClickRemove():** the user can remove a member from the club and the remove_member API is called

<aside>
🚧 **Services**

</aside>

### user service

- getMyProfile() → User
- editMyProfile(user: User) → User
- deleteAccount() → void
- getUserById(id: string) → User
- getMyClubs() → Array<Club>
- participateInEnrollment(clubId: string, postId: string) → void
- unparticipateInEnrollment(clubId: string, postid: string) → void
- participateInScheduling(clubId: string, postId: string) → void
- registerNewClub(accessCode: string) → Club
- leaveClub(clubId: string) → void

### auth service

- signUp() → User
- signIn() → User
- logout() → void

### club service

- addClub(club: Club) → Club
- getClub(clubId: string) → Club
- editClub(club: Club) → Club
- deleteClub(clubId: string) → void
- getMembers(clubId: string) → Array<User>
- removeMember(clubId: string, userId: string) → void
- assignRole(clubId: string, userId: string, role: Role) → User
- getEvents(clubId: string) → Array<Event>
- createEvent(clubId: string) → Event
- getTags(clubId: string) → Array<Tag>
- addTag(clubId: string) → Tag

### post service

- getPosts() → Array<Post>
- createPost(clubId: string) → Post
- getPost(postId: string) → Post
- editPost(postId: string) → Post
- deletePost(postId: string) → void
- getComments(postId: string) → Array<Comment>
- createComment(postId: string) → Comment
- getClubPosts(clubId: string) → Array<Post>

### comment service

- editComment(commentId: string) → Comment
- deleteComment(commentId: string) → void

### event service

- getEvent(eventId: string) → Event
- editEvent(eventId: string) → Event
- deleteEvent(eventId: string) → void

### enrollment service

- getParticipationStatus(postId: string) → Enrollment
- closeEnrollment(postId: string) → void

### scheduling service

- getParticipationStatus(postId: string) → Enrollment
- closeScheduling(postId: string) → void

### tag service

- getTag(tagId: string) → Tag
- editTag(tagId: string) → Tag
- deleteTag(tagId: string) → void

---

## Frontend Relations

![IMG_0382.JPG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5b37412a-6b70-4582-addb-a7a952e2f754/IMG_0382.jpg)

---

## Backend Design

![Screen Shot 2022-10-29 at 4.14.47 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f646c1a5-9651-41e2-bea3-c1c623499d01/Screen_Shot_2022-10-29_at_4.14.47_PM.png)

![Screen Shot 2022-10-29 at 4.14.55 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/309b747c-1903-4608-b6c7-068044be0754/Screen_Shot_2022-10-29_at_4.14.55_PM.png)

---

# Implementation Plan

![Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/026ab1e0-570e-4c2f-b296-7ad34042bd35/Untitled.png)

![Screen Shot 2022-10-29 at 4.19.08 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b95b16e0-5454-47ec-acad-fee812dd0d42/Screen_Shot_2022-10-29_at_4.19.08_PM.png)

---

# Testing

## Testing Plan

### Unit Testing

- Test each component, module, view
- Expected code coverage: 90%
- Libraries to be used:
    - React: jest, react testing library
    - Django: python unit test

### Functional Testing

- Test each API
- Libraries to be used:
    - React: jest, react testing library
    - Django: python unit test

### Integration Testing

- To be tested through CI (continuous integration)
- Planning to use github actions