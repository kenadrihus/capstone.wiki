# Initial Requirements
## I494 Team 07

### 1. Login and Registration via Google

#### Create Profile:
- **Trigger:** This workflow is triggered via a button on the Home Screen that will be titled 'Create Account.'
- **Details:** The user will create account via Google login flow. When the information is received back from Google the system will automatically create an account for the user and present a screen asking for additional profile information.
- **Access:** Private
- **Required Field(s):**
  - School Email (Email)*, Comes from Google
  - Last Name (String)*, Comes from Google
  - First Name (String)*, Comes from Google
  - Phone Number (String, Max 10)*
- **Input Field(s):**
  - School Email (Email)*, Comes from Google
  - Last Name (String)*, Comes from Google
  - First Name (String)*, Comes from Google
  - Picture URL (String), Comes from Google
  - Phone Number (String, Max 10)*
  - Biography (Long String, Max 255)
  - Subscribe (Boolean)
- **Action(s):** User proceeds to 'Log in' button which saves the information to the database and takes them to 'View Profile".
- **Exception(s):** If email or account already exists, automatically login.

#### Login:
- **Trigger:** This workflow is triggered via a button on the home screen that will be titled 'Login.' This will be the standard Google Login button that is required by Google for using their Login flow.
- **Details:** The user will login via Google login flow. Once the user is authenticated, the system will assign its own session variables to maintain the login state. Demographic information will be taken from the database and assigned to session variables for use in other areas of the system.
- **Access:** Private
- **Required Field(s):** School Email (Email)*, Comes from Google/Verified Against System Database
- **Input Field(s):** School Email (Email)*, Comes from Google/Verified Against System Database*
- **Action(s):** Proceeds to 'Home' on successful login. Session Variables Set (Email, User ID, First Name, Auth Token)
- **Exception(s):** If an email does not exist, throw the user into the 'Registration via Google' flow.

#### Edit Profile:
- **Trigger:** This workflow is triggered by an "Edit Profile" button on the user's profile page
- **Details:** Allows users to update information as it changes/they have things they are wanting to add/delete. Some information will be immutable.
- **Access:** Any user logged into their own account.
- **Required Field(s):**
  - School Email (Email*), NOT EDITABLE
  - Last Name* (string), Pre-populated, EDITABLE
  - First Name*(string), Pre-populated, EDITABLE
  - Phone number* (String, Max 11), Pre-populated, EDITABLE
  - Subscribe (Boolean), EDITABLE
- **Input Field(s):** (Same as Required Fields)
- **Action(s):** "Save Profile" button saves new updated information to database and can be viewed upon page refresh
- **Exception(s):** If a required field isn't populated by the user then profile edit won't save or update the database until filled with appropriate information.

#### View Profile:
- **Trigger:** The workflow is triggered via a button called "View Profile"
- **Details:** Edit their profile in the system. All fields will not be able to be edited by the user
- **Access:** All users who have created a profile in our system
- **Required Field(s):**
  - Email (Email)
  - Last Name* (String)
  - First Name* (String)
  - Phone Number* (String, Max 11)
  - Biography (Long String, Max 300)
- **Input Field(s):** N/A
- **Action(s):** Users can click 'Edit Profile' to edit the profile.
- **Exception(s):** A user should not be able to view another user's profile. If this is attempted, the user should be thrown to their own profile.
### 2. Settings & Privacy

#### Privacy:
- **Trigger:** This workflow is triggered via a button titled 'View Profile' that is available when a user is viewing their own profile.
- **Details:** The user is in full control of what parts of the content that they post is shared with others.
- **Access:** Private (a user can only access their own privacy settings)
- **Required Field(s):** N/A
- **Input Field(s):**
  - Online (Boolean)
  - Search History (Boolean)
- **Action(s):** 'Save Account Settings' button saves the information to the database. Proceeds to 'View Profile' on successful save.
- **Exception(s):** Any explicit content can be deleted by admins.

### 3. Network/Interactions

#### Friend Requests:
- **Trigger:** This workflow is triggered when a user makes a request to be another user's friend via a button labeled 'Add Friend'
- **Details:** User has the option to send a request to other users
- **Access:** Private (Only the user has access to their profile settings and their personal email to see friend requests)
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** This workflow will be processed when the user submits the request to add the friend
- **Exception(s):** 1.) If the user does not hit the 'Add Friend' button after searching their profile, the friend request will not be sent

#### Manage Network:
- **Trigger:** This workflow is triggered by a "Manage Network" icon on the homepage and also profile
- **Details:** User has access to adding and remove people, decline or accept requests to join network or group
- **Access:** Private Logged in users
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** "Confirm" pop up that allows users to confirm their change or deny if they decide not to.
- **Exception(s):** Deleting someone who's already deleted you, Adding someone to your network they're already in
#### Report:
- **Trigger:** This workflow is triggered by a user reporting an interaction with another user via a 'Report' option
- **Details:** User has the ability to help filter explicit content and graphic information
- **Access:** Public
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** "Confirm" pop up that allows users to confirm that they are about to report an interaction on the site for being inappropriate
- **Exception(s):** The user can cancel a report if they so chose to

#### Create Group:
- **Trigger:** This workflow is triggered by a "Create Group" button in the homepage and user profile page
- **Details:** The user can create a group and name and describe it something that is relevant to its purpose
- **Access:** Public
- **Required Field(s):** Group Name (String*)
- **Input Field(s):**
  - Group Name (String*)
  - Group Description (Long string, max 500)
  - Security (Boolean)
- **Action(s):** Clicks "Save" and group is created and saved
- **Exception(s):** Giving wrong input types

#### Group Interactions:
- **Trigger:** This workflow is triggered by a 'Confirm Leave' or 'Confirm Join' button.
- **Details:** This prompts the user to confirm that they want to join or leave the group that they are interacting with
- **Access:** Public
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** The user will be prompted to select and confirm when joining and leaving a group
- **Exception(s):** N/A
### 4. Notifications & Alerts

#### Profile Change Confirmation:
- **Trigger:** This workflow is triggered when a user makes changes with the 'Edit Profile' button.
- **Details:** The confirmation will briefly explain the change that occurred, such as the 'Profile Picture Changed'
- **Access:** Private (Only the user has access to their profile settings and their personal email)
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** 'Save Changes' button saves the information to the database. Proceeds to 'View Profile' on successful save.
- **Exception(s):** 2.) If the user does not make a change, the last saved option will override the process 3.) If the user does not click the 'Save Changes' button, the changes will not be saved

#### Notifications:
- **Trigger:** This workflow is triggered by a user receiving a notification when a backend interaction happens with another user via their profile or posting.
- **Details:** The notification will be briefly explain the action that occurred, such as '[User] has sent you a message'
- **Access:** Private (Only the user has access to their notifications from their profile)
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** Notification will be sent to the user from our system
- **Exception(s):** 1). If the user does not have an interaction, they will not receive a notification

### 5. Feed

#### Feed:
- **Trigger:** This workflow is triggered by user opening up website, accessible again via button titled "Home"
- **Details:** The user's personalized feed of articles and content that is selected by and for them and their preferences.
- **Access:** Private: Logged in User
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** User can click on article(s) and engage/interact with feed
- **Exception(s):** User should not be able to post anything harmful/derogatory against anyone or anything
### 6. Resource Hub

#### Resource Hub:
- **Trigger:** Workflow is triggered by a button titled on navigation titled "Resources"
- **Details:** Updated resources page of relevant information and help offered by IU and locally and information regarding dates and times of events
- **Access:** Private: User's who are logged in
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** User's can click on website of resource(s) and bookmark local events they're interested in
- **Exception(s):** User should not be able to add their own events or edit resources

### 7. Messaging/Chat

#### Send Message:
- **Trigger:** This workflow is triggered by the user clicking 'New Message'.
- **Details:** The user should be able to send chat messages to other users in their network. They will be able to personalize what things they see in the email and they can unsubscribe from the email or directly in the app.
- **Access:** Private: Sender and Receiver of message
- **Required Field(s):** N/A
- **Input Field(s):** Message (String)
- **Action(s):** Users can click 'New Message' icon to send a new message
- **Exception(s):** A user should not be able to send or receive messages from another user's profile that is outside of the

#### React to Message:
- **Trigger:** This workflow is triggered by user double clicking a message.
- **Details:** The user should be able to send reactions to chat messages received.
- **Access:** All users who have received a message.
- **Required Field(s):** N/A
- **Input Field(s):** N/A
- **Action(s):** Users can click on received messages triggering a pop up of reaction icons.
- **Exception(s):** N/A

### 8. Newsletter

#### Subscribe:
- **Trigger:** This workflow will be triggered as a default by the user making an account.
- **Details:** The email will be sent to everyone that has an account. The email will be sent weekly.
- **Access:** All users who have created a profile in the system.
- **Required Field(s):** Email (String)*
- **Input Field(s):** N/A
- **Action(s):** The user will proceed to "View Profile".

#### Personalize:
- **Trigger:** This workflow will be triggered as a default by the user going to ‘View Profile’.
- **Details:** When viewing their profile, there will be a section in which email preferences are listed. They can adjust what content they get from the website.
- **Access:** All users who have created a profile in the system.
- **Required Field(s):** Email (String)*
- **Input Field(s):** N/A
- **Action(s):** The user will proceed to "View Profile".

#### Unsubscribe:
- **Trigger:** This workflow will be triggered by them going to ‘view profile’ and selecting a button that reads: “opt out from emails”.
- **Details:** The unsubscribe feature will allow the user to discontinue receiving weekly emails from Friends4Life.
- **Access:** All users who have created a profile in the system.
- **Required Field(s):** Email (String)*
- **Input Field(s):** N/A
- **Action(s):** The user will proceed to "View Profile".

### 9. Search

#### Search:
- **Trigger:** The search workflow will be triggered by the user typing in a keyword in the input box for search.
- **Details:** The user can use the search box to look for other users, groups, and resources.
- **Access:** All users who have created a profile in the system.
- **Required Field(s):** Search query (string)
- **Input Field(s):** Search query (String)
- **Action(s):** Once the user clicks enter, they are redirected to a page with a list of results from their search.
- **Exception(s):** The results should return results that are related, otherwise it will show a message that shows that no results were found based on the criteria that the user searched for.

### 10. Daily Journal

#### Daily Journal:
- **Trigger:** This workflow will be triggered after 3pm on the user’s system time, the user will see a button called ‘Check-in’ on the bottom right corner. This button is disabled from 12AM-2:59PM based on the user’s system time.
- **Details:** The user will be presented with 5 emojis ranging from excited to sad and/or angry. The responses will be recorded via the unicode for the emoji, and it will be stored in a table that will retain the reactions for the last year.
- **Access:** Private
- **Required Field(s):** N/A
- **Input Field(s):**
  - Emoji response (String)
  - Message (String)
- **Action(s):** The user will click a button labeled ‘Check in’ at the bottom right of the screen. From there, a screen will overlay that will ask them to select an emoji, and they can enter a message that corresponds to the emoji they selected.
- **Exception(s):** If the user does not complete the interaction, they don’t r