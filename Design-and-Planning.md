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

![%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%82%E1%85%B3%E1%86%AB%20%E1%84%83%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%8B%E1%85%A5%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%86%B7 drawio%20(3)](https://user-images.githubusercontent.com/69137622/198821963-b145cb8b-a516-4e43-a110-c267d01d19e7.png)

---

## Backend E-R Model

![%EC%A0%9C%EB%AA%A9%20%EC%97%86%EB%8A%94%20%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8 drawio%20(2)](https://user-images.githubusercontent.com/69137622/198821977-b68e00e2-fbe6-4a50-9dd4-2c711de1755e.png)

---

## Backend Schema

![Udong](https://user-images.githubusercontent.com/69137622/198821988-6c7f2607-6b75-48a5-aa4f-2b8dbafae033.png)

---

## Frontend View Design

### **View**

피그마 링크: [[https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/우동-(Udong)?node-id=0%3A1](https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/%EC%9A%B0%EB%8F%99-(Udong)?node-id=0%3A1)](https://www.figma.com/file/HwWkjxweWR4CW0226uXNFW/%EC%9A%B0%EB%8F%99-(Udong)?node-id=0%3A1)

![Screen%20Shot%202022-10-29%20at%203 48 59%20PM](https://user-images.githubusercontent.com/69137622/198822006-ede2b4bd-aa74-4584-a6a6-b458bd4f11de.png)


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

![IMG_0378](https://user-images.githubusercontent.com/69137622/198822034-39cb0ded-0787-4b32-b9fc-13fcea3d3619.jpg)

![IMG_0379](https://user-images.githubusercontent.com/69137622/198822038-a4e17291-222c-424c-88cb-d466751cffec.jpg)

****************Services****************

![IMG_0381](https://user-images.githubusercontent.com/69137622/198822043-77d71a3b-f9c8-4015-9406-8f22b2022dd6.jpg)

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

![IMG_0382 JPG](https://user-images.githubusercontent.com/69137622/198822084-4c4c966b-c797-4eff-b76a-cfd544904907.jpg)

---

## Backend Design

<img width="1292" alt="Screen%20Shot%202022-10-29%20at%204 14 47%20PM" src="https://user-images.githubusercontent.com/69137622/198822108-1b43f4fa-c2ae-4b3d-8d15-16e809318781.png">
<img width="1291" alt="Screen%20Shot%202022-10-29%20at%204 14 55%20PM" src="https://user-images.githubusercontent.com/69137622/198822109-6439aa28-9ba9-407f-8b0c-34b00d4cad5f.png">

---

# Implementation Plan

![Untitled](https://user-images.githubusercontent.com/69137622/198822123-58c809f2-0b2c-4856-ad66-0fd5eebb6c68.png)

![Screen%20Shot%202022-10-29%20at%204 19 08%20PM](https://user-images.githubusercontent.com/69137622/198822135-94c115a5-2dc5-4563-b147-f5f1fbf43305.png)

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