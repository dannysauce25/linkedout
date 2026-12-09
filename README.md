# Linked Out

Turn everyday life into an adventure. Linked Out is a gamified side-quest app that encourages users to explore new interests, step outside their comfort zones, and take on side quests, earning XP and levelling up along the way.

## Table of Contents

- [Team Information](#team-information)
- [Project Description](#project-description)
- [User Stories](#user-stories)
- [Use Cases](#use-cases)
- [Minimal Viable Product (MVP)](#minimal-viable-product-mvp)
- [Entities](#entities)
- [Implementation Notes](#implementation-notes)
- [API Usage](#api-usage)
- [How to Run](#how-to-run)

---

## Team Information

| Name | GitHub | Email | Message for Your Future Self |
|------|--------|-------|------------------------------|
| Pauline Nguyen | [papql](https://github.com/papql) (commits from "meow" are Pauline's laptop) | pauline.nguyen@mail.utoronto.ca | kinda want molly tea |
| Lucy Liu | [NOVAx1216-coder](https://github.com/NOVAx1216-coder) | lucymeichen.liu@mail.utoronto.ca | Locked in and Linked Out! |
| Joon Park | [kdaster](https://github.com/kdaster) | jooner.park@mail.utoronto.ca | |
| Serena Ganbaatar | [serena-gb](https://github.com/serena-gb) | saruul.ganbaatar@mail.utoronto.ca | This too shall pass. |
| Isaac Wan | [isaacwan-dev](https://github.com/isaacwan-dev) | isaac.wan@mail.utoronto.ca | We can do this |
| Daniel Park | [dannysauce25](https://github.com/dannysauce25) | daniell.park@mail.utoronto.ca | One quest at a time. |

[Back to top](#linked-out)

---

## Project Description

Linked Out makes trying new things feel like a game. Users pick side quests (small real-world activities), complete them to earn XP and level up, find quests near them on a map, get quests recommended to them, write journal entries about what they did, and add their own quests for others to try.

**Domain:** Side quest app focused on productivity and entertainment.

[Back to top](#linked-out)

---

## User Stories

| # | Lead | User story |
|---|------|------------|
| 1 | Lucy | As a user, I want to set up my personal info (username, profile picture) and see my current level, so that I can personalize my account page. |
| 2 | Daniel | As a user, I want to start side quests, then complete, cancel, or star them from my Home page and see my finished quests in a history, earning XP when I complete one, so that I can track my progress and feel accomplished as it grows. |
| 3 | Pauline | As a user, I want to save a written reflection and an optional photo for a side quest, so that I can revisit what I did and remember what I learned or enjoyed. |
| 4 | Serena | As a user, I want to see the side quests near me on a map, so that I can find one I can easily get to and start it. |
| 5 | Joon | As a user, I want to receive a list of recommended side quests, so that I can choose side quests I am interested in. |
| 6 | Isaac | As a user, I want to add my own side quests to the app and browse a collection of default side quests, so that I always have quests to complete. |

[Back to top](#linked-out)

---

## Use Cases

Click a use case to expand it. Every use case uses the same format: lead, primary actor, goal, preconditions, trigger, main success scenario, alternative flows (numbered by the step they branch from), and postconditions.

<a id="use-case-1-profile"></a>
<details>
<summary><strong>Use Case 1: Profile</strong></summary>

**Lead:** Lucy Liu <br>
**Primary actor:** App user <br>
**Goal:** Create an account, log in, and see and personalize a profile that shows the user's level.

A user's account keeps their username, password, EXP, and profile picture, so all of them survive closing and restarting the app. A user's level comes from their EXP: every 300 EXP is one level.

#### 1.1 Sign Up

**Preconditions:**

1. The app is open on the Log In page.

**Trigger:** The user clicks "Don't have an account? Sign up" at the bottom of the Log In page.

**Main success scenario:**

1. The system shows the Sign Up page.
2. The user enters a username and a password and clicks "Create account".
3. The system checks that the username is not blank and not taken, and that the password is not blank.
4. The system creates the account with 0 EXP and no profile picture, and saves it.
5. The system switches to the Log In page with the username already filled in and shows an "account created" message.

**Alternative flows and exceptions:**

- **3a.** The username is blank: the system shows "Please input a valid username."
- **3b.** The username is taken: the system shows "Username already exists! Please Login."
- **3c.** The password is blank: the system shows "Please input a valid password."

**Success postcondition:** The new account is saved and is still there after restarting the app. <br>
**Failure postcondition:** No account is created and the user stays on the Sign Up page.

#### 1.2 Log In

**Preconditions:**

1. The user has an account.

**Trigger:** The user clicks "Log in" on the Log In page.

**Main success scenario:**

1. The user enters their username and password and clicks "Log in".
2. The system checks that both fields are filled in, that the account exists, and that the password matches.
3. The system remembers the user as the current user and opens the Home page.
4. The profile card at the top of the Home page loads the user's profile (see 1.3).

**Alternative flows and exceptions:**

- **2a.** The username is blank: the system shows "Please input a valid username."
- **2b.** The password is blank: the system shows "Please input a valid password."
- **2c.** No account has that username: the system shows "Username does not exists! Please Sign up."
- **2d.** The password is wrong: the system shows "Incorrect password. Please try again."

**Success postcondition:** The user is logged in and sees the Home page. <br>
**Failure postcondition:** The user stays on the Log In page.

#### 1.3 View Profile

**Preconditions:**

1. The user is logged in.

**Trigger:** The user logs in, or the Home page is shown again after a change to the profile.

**Main success scenario:**

1. The system loads the current user's username, profile picture, EXP, and level.
2. The profile card at the top of the Home page replaces its placeholders with the user's username, level, EXP bar, and profile picture.

**Alternative flows and exceptions:**

- **1a.** No user is logged in: the system shows "Please log in first."
- **2a.** The user has no profile picture yet, or the saved picture is not a PNG or JPG: the system shows the default picture.

**Success postcondition:** The profile card shows the user's own data. Nothing is saved. <br>
**Failure postcondition:** The placeholders stay and no data is changed.

#### 1.4 Set Profile Picture

**Preconditions:**

1. The user is logged in.
2. The user has at least one PNG or JPG picture on their device.

**Trigger:** The user clicks the camera icon on the profile card on the Home page.

**Main success scenario:**

1. The system opens a file chooser that shows PNG and JPG images.
2. The user picks an image and clicks "Open".
3. The system saves the picture to the user's account.
4. The new picture appears on the profile card right away, and is still there the next time the user logs in.

**Alternative flows and exceptions:**

- **2a.** The user clicks "Cancel" in the file chooser: the old profile picture is kept.
- **2b.** No picture was chosen: the system shows "Please choose a picture."
- **3a.** No user is logged in: the system shows "Please log in!"

**Success postcondition:** The new picture is saved to the user's account and is still shown after the next login. <br>
**Failure postcondition:** The user sees an error message and the old picture stays.

</details>

<a id="use-case-2-progress"></a>
<details>
<summary><strong>Use Case 2: Progress</strong></summary>

**Lead:** Daniel Park <br>
**Primary actor:** App user <br>
**Goal:** Start side quests, complete or cancel them, star favourites, and see progress on the Home and History pages.

A quest the user hasn't started yet has no progress ("Not Started"). Once started it is In Progress, and from there it becomes either Completed or Cancelled. Progress and stars belong to each user, rather than to the shared quest, so one user's progress never shows up for another user. Both survive restarting the app.

#### 2.1 Accept Quest

**Preconditions:**

1. The quest exists in the side quest catalogue.
2. The user can see the quest on a map pin's preview, in the Home page's recommended quests, or on the Recommended page.

**Trigger:** The user clicks "Start Quest".

**Main success scenario:**

1. The system checks that the quest exists and that the user is not already doing it and has not completed it.
2. The system saves the quest as In Progress for this user, with the current time as its start time.
3. The system shows "Quest started: (quest name)".
4. The quest appears under Current Quests on the Home page.

**Alternative flows and exceptions:**

- **1a.** The user is already doing this quest: the system shows "You're already doing this quest."
- **1b.** The user has already completed this quest: the system shows "You've already completed this quest."
- **1c.** The quest no longer exists: the system shows "This quest no longer exists."
- **1d.** The user cancelled this quest before: the quest can be started again, and the new attempt replaces the cancelled one.

**Success postcondition:** The quest is saved as In Progress with its start time and is still there after restarting the app. <br>
**Failure postcondition:** Nothing is saved.

#### 2.2 Complete Quest

**Preconditions:**

1. The user has started the quest and it is still in progress.
2. The user is on the Home page.

**Trigger:** The user clicks "Complete Quest" on one of their Current Quests.

**Main success scenario:**

1. The system checks that the quest is in progress.
2. The system checks that the user has completed fewer than 5 quests today.
3. The system checks that at least 10 minutes have passed since the quest was started.
4. The system marks the quest Completed with the current time.
5. The system adds the quest's EXP to the user and saves both.
6. The system shows "Quest complete! +40 EXP", plus "Level up!" if the user's level went up, and the quest moves from Current Quests to the History page.
7. The system asks "Would you like to write a journal entry for this quest?", and opens the Journal ([Use Case 3](#use-case-3-create-a-journal-entry)) if the user clicks "Yes".

**Alternative flows and exceptions:**

- **1a.** The quest is not in progress (already completed or cancelled): the system shows an error such as "This quest is already completed."
- **1b.** The quest no longer exists: the system shows "This quest no longer exists."
- **2a.** The user has already completed 5 quests today: the system shows "You've hit today's limit of 5 quests. Come back tomorrow!"
- **3a.** Less than 10 minutes have passed: the system shows "Too soon! Wait N more minutes before completing."
- **7a.** The user declines to write a journal entry: the system stays on the Home page. The completion is still saved.

In alternative flows 1a to 3a nothing is saved and no EXP is given. The 10-minute and 5-per-day rules stop users from farming EXP.

**Success postcondition:** The quest is saved as Completed with its completion time, the user's EXP goes up, and both are still there after restarting the app. <br>
**Failure postcondition:** The quest stays in progress and no EXP is given.

#### 2.3 Cancel Quest

**Preconditions:**

1. The quest is in progress for this user.
2. The user is on the Home page.

**Trigger:** The user clicks "Cancel Quest" on one of their Current Quests.

**Main success scenario:**

1. The system asks "Cancel (quest name)? You won't get EXP for it."
2. The user clicks "Yes".
3. The system checks that the quest is in progress.
4. The system marks the quest Cancelled with the current time and saves it.
5. The system shows "Quest cancelled. No EXP this time." and the quest moves to the Cancelled list on the History page.

**Alternative flows and exceptions:**

- **2a.** The user clicks "No": nothing changes.
- **3a.** The quest is not in progress: the system shows an error.

**Success postcondition:** The quest is saved as Cancelled and no EXP is given. <br>
**Failure postcondition:** The quest's status is unchanged.

#### 2.4 View Progress

**Preconditions:**

1. None. If nobody has logged in, progress is kept for a guest user.

**Trigger:** The user opens the Home page or the History tab, or Use Case 2.1, 2.2 or 2.3 finishes.

**Main success scenario:**

1. The system loads the user's quests.
2. The Home page shows the quests in progress under Current Quests, each with "Complete Quest" and "Cancel Quest" buttons.
3. The user opens the History tab.
4. The system shows a summary, for example "2 quests completed · 60 EXP earned".
5. The system lists the Completed and Cancelled quests, newest first, each with its EXP and date.

**Alternative flows and exceptions:**

- **1a.** A quest was deleted from the catalogue: the system skips that row.
- **2a.** The user has no quests in progress: the Home page shows "There are no current quests yet."
- **5a.** The user has no completed or cancelled quests: the History page shows "Completed quests will show up here." and "No cancelled quests."

**Success postcondition:** The Home and History pages show the user's saved quest progress. Nothing is saved. <br>
**Failure postcondition:** An error is shown and no data is changed.

#### 2.5 Star Quest

**Preconditions:**

1. The quest exists in the side quest catalogue.
2. The user can see the quest's heart on the Home page or the Recommended page.

**Trigger:** The user clicks a quest's heart.

**Main success scenario:**

1. The system checks that the quest exists.
2. The system saves the star (or removes it, if the heart is turned off) for this user only.
3. The Recommended page shows the heart filled in for each quest this user has starred.

**Alternative flows and exceptions:**

- **1a.** The quest no longer exists: the system shows "This quest no longer exists."

**Success postcondition:** The star is saved for this user and is still there after restarting the app. <br>
**Failure postcondition:** Nothing is saved.

</details>

<a id="use-case-3-create-a-journal-entry"></a>
<details>
<summary><strong>Use Case 3: Create a Journal Entry</strong></summary>

**Lead:** Pauline Nguyen <br>
**Primary actor:** App user <br>
**Goal:** Save a reflection for a side quest and reopen it later.

**Preconditions:**

1. The user is logged in.
2. At least one quest is listed in the Journal under Completed, In Progress, or Cancelled.

**Trigger:** The user selects "View Entry" for a quest in the Journal.

**Main success scenario:**

1. The system opens the journal editor for the selected quest. It shows the quest's name and loads the saved entry if there is one; otherwise the editor is empty.
2. The user writes or revises a reflection.
3. The user clicks the back arrow. The system asks whether to save the changes.
4. The user selects "Save".
5. The system saves the entry on the device for that quest and returns the user to the Journal list.
6. The user can select "View Entry" again to see the saved reflection, including after restarting the app.

**Alternative flows and exceptions:**

- **1a.** The saved entry cannot be read: the system shows an error and keeps the user on the Journal list.
- **3a.** The user made no changes: the system returns straight to the Journal list.
- **4a.** The user selects "Don't Save": the system discards the changes and returns to the Journal list.
- **5a.** The save fails: the system shows an error and keeps the draft open so the user can try again.

**Success postcondition:** One entry is saved for the selected quest. Saving a revision replaces that quest's previous entry. <br>
**Failure postcondition:** No new version is saved, and any previously saved entry stays as it was.

**Extra features beyond the MVP:**

1. **Insert Photo:** the user chooses one image from their device and sees a preview in the editor. A readable image is saved with the reflection. An unreadable image shows an error and leaves the draft open.
2. **Spell Check:** the system checks the draft using Canadian English and shows suggested replacements. The user can apply a suggestion or keep their wording. If the check fails, the user can still save the draft.

</details>

<a id="use-case-4-find-a-nearby-side-quest-on-the-map"></a>
<details>
<summary><strong>Use Case 4: Find a Nearby Side Quest on the Map</strong></summary>

**Lead:** Serena Ganbaatar <br>
**Primary actor:** App user <br>
**Goal:** See which side quests are near the user and start one of them from the map.

**Preconditions:**

1. The user is logged in.
2. The system has a location for the user. In the MVP this is a fixed default (U of T St. George campus).

**Trigger:** The user opens the Map page.

**Main success scenario:**

1. The system reads the user's location and the current search radius (2 km the first time).
2. The system loads the side quests that have a location and keeps the ones inside the radius.
3. The system shows a map centred on the user, with a "you are here" marker, the search area, and one pin for each nearby quest.
4. The user selects a pin.
5. The system shows a preview of that quest: title, theme, XP, and distance from the user.
6. The user selects "Start Quest".
7. The system starts the quest as in [Use Case 2.1](#use-case-2-progress) and shows "Quest started: (quest name)".

**Alternative flows and exceptions:**

- **2a.** The quests cannot be loaded: the system shows the map and the "you are here" marker with no pins, and an error with a "Retry" button.
- **3a.** No quests are inside the radius: the system shows the map with no pins and the message "No side quests within N km. Try a larger radius."
- **3b.** The map images cannot be downloaded (for example, no internet): the marker and pins are still drawn on a blank background, so the user can still select a pin.
- **4a.** The user changes the radius instead of selecting a pin: the system repeats steps 2 and 3 with the new radius.
- **6a.** The user clicks "Close": the system hides the preview and returns to step 3 with the same pins.
- **7a.** The quest cannot be started (already in progress, already completed, or deleted): the system shows the matching message from Use Case 2.1 and the user stays on the map.

**Success postcondition:** The selected quest is saved as In Progress (by Use Case 2.1). Finding nearby quests itself saves nothing. <br>
**Failure postcondition:** The user stays on the Map page and no data is changed.

**Features that can be added later:**

1. Real user location in place of the fixed default: the user types an address that a geocoding service converts to coordinates, or the location is looked up from the user's network.
2. Filtering pins by theme.
3. Different pin colours for not started, in progress, and completed quests (with [Use Case 2](#use-case-2-progress)).

</details>

<a id="use-case-5-recommend-quests"></a>
<details>
<summary><strong>Use Case 5: Recommend Quests</strong></summary>

**Lead:** Joon Park <br>
**Primary actor:** App user <br>
**Goal:** Get a ranked list of side quests that fit the user's interests, preferred activity type, available time, and budget, and start one of them.

**Preconditions:**

1. The user is logged in.
2. The quest catalogue has loaded.

**Trigger:** The user clicks the grey arrow at the bottom of the Home page.

**Main success scenario:**

1. The system checks whether the user already has recommendations. There are none yet, so it opens the Questionnaire page.
2. The user chooses indoor, outdoor or either; how much time they have (under 10 minutes up to over 60 minutes); a budget (free up to over $50); and up to 10 interests from the tags used by the quests in the catalogue.
3. The user clicks "Get Recommendations".
4. The system keeps the quests whose time and cost are no bigger than the user's limits. It scores each one: up to 5 points for the share of the user's interests the quest matches, plus 2 points if the activity type matches. It sorts the quests from best to worst.
5. The system opens the Recommended page, which lists each quest's name, time, budget, and EXP. The Home page's "Recommended for you" row shows the first 6 quests.
6. The user clicks "Start Quest" on a quest.
7. The system starts the quest as in [Use Case 2.1](#use-case-2-progress). The quest's card disappears from both lists and the quest appears under Current Quests on the Home page.

**Alternative flows and exceptions:**

- **1a.** The user already has recommendations: the grey arrow opens the Recommended page instead. The user can click "Retake questionnaire" to go back to step 2 and get a new list.
- **3a.** The user has not chosen an activity type, a time, and a budget: the system shows "Please answer all questions." and the user stays on the Questionnaire page.
- **3b.** The user tries to choose more than 10 interests: the questionnaire stops accepting interests at 10, and the system rejects a longer list with "Please choose at most 10 interests."
- **3c.** The user chooses no interests: the system still ranks the quests that fit, using the activity type only.
- **4a.** No quest fits the user's time and budget: the system shows "No quests match. Try a bigger budget or more time." and the user stays on the Questionnaire page.
- **5a.** The user clicks the grey back arrow: the system returns to the Home page. Until the questionnaire has produced a list, the Home row shows "Click the grey arrow to start a Questionnaire!" instead of quest cards.
- **7a.** The quest cannot be started (for example, it no longer exists): the system shows the message from Use Case 2.1 and the list does not change.
- **7b.** The user later cancels the quest ([Use Case 2.3](#use-case-2-progress)): the quest returns to both lists in its original position.

Quests the user has in progress or has completed are never recommended, so they cannot be started twice. Cancelled quests can be recommended again.

**Success postcondition:** The ranked list is shown, and the chosen quest is saved as In Progress. Recommending itself saves nothing. <br>
**Failure postcondition:** The user stays on the Questionnaire page and no data is changed.

</details>

<a id="use-case-6-add-side-quests"></a>
<details>
<summary><strong>Use Case 6: Add Side Quests</strong></summary>

**Lead:** Isaac Wan <br>
**Primary actor:** App user <br>
**Goal:** Add a custom side quest, with its description, activity type, budget, expected time, location, and interests, to the quest catalogue, which also holds the default side quests that come with the app.

**Preconditions:**

1. The user is logged in.
2. The quest catalogue has loaded.

**Trigger:** The user opens the Add Quest tab.

**Main success scenario:**

1. The system shows the Add Quest form.
2. The user enters a description and picks an activity type (indoor, outdoor or either), a budget in CAD, an expected time in minutes, a location on the map, and up to 5 interests.
3. The user clicks "Add Quest".
4. The system sorts the budget and expected time into their categories (for example, "under $20" or "under 30 minutes").
5. The system saves the quest as a custom quest worth 20 XP and shows: Added "(quest description)"! It's worth 20 XP.

**Alternative flows and exceptions:**

- **2a.** The user goes to another page before finishing: the form keeps what was entered until the user comes back.
- **3a.** A field is missing or invalid (no description, a negative budget, an expected time of 0 minutes or less, no location, no interests, or more than 5 interests): the system shows a message naming the problem, nothing is saved, and the user returns to step 2.
- **5a.** The save fails: the system shows "Your Side Quest couldn't be saved. Please try again."

**Success postcondition:** The new side quest is saved in the quest catalogue. It starts as Not Started and not starred, and it is available to the rest of the app (for example, as a pin on the map). <br>
**Failure postcondition:** The user stays on the Add Quest tab, sees the error message, and no data is changed.

**Features that can be added later:**

1. Inviting other users to complete a quest together when adding it.

</details>

[Back to top](#linked-out)

---

## Minimal Viable Product (MVP)

| Team member | MVP use case | Full use case |
|-------------|--------------|---------------|
| Lucy | Set Profile Picture | [Use Case 1.4](#use-case-1-profile) |
| Daniel | Accept, Complete, Cancel, and Star Quests, and View Progress | [Use Cases 2.1 to 2.5](#use-case-2-progress) |
| Pauline | Create a Text Journal Entry | [Use Case 3](#use-case-3-create-a-journal-entry) |
| Serena | Find a Nearby Side Quest on the Map | [Use Case 4](#use-case-4-find-a-nearby-side-quest-on-the-map) |
| Joon | Recommend Quests | [Use Case 5](#use-case-5-recommend-quests) |
| Isaac | Create Side Quests | [Use Case 6](#use-case-6-add-side-quests) |

Each MVP below lists what is in scope and the limits that were chosen on purpose. The steps themselves are in the full use case.

<details>
<summary><strong>Lucy: Set Profile Picture</strong></summary>

**MVP scope:** The user picks a PNG or JPG picture from their device, and it appears on their profile card right away and after the next login.

**MVP limits:**

1. Only PNG and JPG pictures are accepted.
2. The user cannot crop the picture. The app scales it to fill the profile picture frame and trims any overflow.

</details>

<details>
<summary><strong>Daniel: Progress</strong></summary>

**MVP scope:** The user can start a quest from the map or the recommendations, complete or cancel it from the Home page, earn EXP for completing it, star favourites, and see completed and cancelled quests on the History page.

**MVP limits:**

1. A quest can only be completed 10 minutes or more after it was started, and at most 5 quests can be completed per day.
2. A cancelled quest gives no EXP, but can be started again.

</details>

<details>
<summary><strong>Pauline: Create a Text Journal Entry</strong></summary>

**MVP scope:** The user opens a quest's journal editor, writes and saves a text reflection, and reopens it after restarting the app.

**MVP limits:**

1. One entry per quest. Saving again replaces the previous entry.
2. Photos and spell check are extra features beyond the text MVP.

</details>

<details>
<summary><strong>Serena: Find a Nearby Side Quest on the Map</strong></summary>

**MVP scope:** The user sees the side quests within a chosen radius of a fixed location and starts one from its pin.

**MVP limits:**

1. The user's location is a fixed default (U of T St. George campus). The app does not detect or ask for a real location.
2. The radius is picked from preset values: 0.5, 1, 2, 5, or 10 km. The default is 2 km.
3. The map shows a "you are here" marker and quest pins. There is no filtering by theme and no pin colour coding.

</details>

<details>
<summary><strong>Joon: Recommend Quests</strong></summary>

**MVP scope:** The user answers a short questionnaire and gets a ranked list of side quests to start.

**MVP limits:**

1. The answers and the resulting list are kept only while the app is open. After restarting, the user fills in the questionnaire again.
2. An interest matches a quest only if it is exactly the same tag. The list of tags is read from the quest catalogue when the app starts.
3. Quests are ranked by interests and activity type only. The quest's location and the user's distance are not used.
4. Quests with the same score appear in random order.

</details>

<details>
<summary><strong>Isaac: Create Side Quests</strong></summary>

**MVP scope:** The user fills in a form to add a custom side quest to the quest catalogue, and it is available to the rest of the app straight away.

**MVP limits:**

1. Every custom quest is worth 20 XP, whatever its expected time.
2. A quest can have at most 5 interests.

</details>

[Back to top](#linked-out)

---

## Entities

Each entity lists the one reason it would need to change (Single Responsibility Principle).

<details>
<summary><strong>Entity 1: SideQuest</strong></summary>

**Owner:** Isaac <br>
**Description:** A side quest, either created by a user or provided as a default quest.

**Instance variables:** name: String, id: String, isIndoor: String, budget: String, expectedTime: String, exp: int, progressLevel: String, location: Location, interests: List&lt;String&gt;, isStarred: boolean, questType: String

**Constants:** CUSTOM_QUEST = "custom quest" (entered by a user), DEFAULT_QUEST = "default quest" (comes with the app)

**Methods:** getters for every instance variable: getName(), getId(), getIsIndoor(), getBudget(), getExpectedTime(), getExp(), getProgressLevel(), getLocation(), getInterests(), isStarred(), getQuestType()

**Business rules:**

- isIndoor is a String because an activity can be indoors, outdoors, or either (indoor, outdoor, either).
- budget has four categories: free, less_than_twenty, less_than_fifty, over_fifty.
- expectedTime has four categories: under_10_minutes, under_30_minutes, under_60_minutes, over_60_minutes.
- exp is worked out from the quest rather than passed in: custom quests are always worth 20, and default quests are worth 20, 40, 60 or 100 depending on their expectedTime.
- progressLevel has four statuses: Not Started, In Progress, Completed, Cancelled.
- A side quest cannot have more than 5 interests.
- questType must be either CUSTOM_QUEST or DEFAULT_QUEST.
- location uses the app's own `Location` entity rather than a map-library type.

**Reason to change:** the information a quest holds, or how its XP is worked out.

</details>

<details>
<summary><strong>Entity 2: User</strong></summary>

**Owner:** Lucy <br>
**Description:** A user of Linked Out.

**Instance variables:** username: String, profilePicturePath: String, exp: int, password: String

**Constants:** EXP_PER_LEVEL = 300

**Methods:** getUsername(), getProfilePicturePath(), getExp(), getPassword(), addExp(int expPerQuest), getLevel(), getExpToNextLevel(), setProfilePicturePath(String path)

**Business rules:**

- The username cannot be blank.
- The password cannot be blank.
- EXP cannot be negative, and a new user starts with 0 EXP.
- EXP only increases when the user completes a quest.
- The level comes from EXP: getLevel() = exp / 300 + 1, and getExpToNextLevel() = 300 - exp % 300.

**Reason to change:** the information an account holds, or how levels are calculated.

</details>

<details>
<summary><strong>Entity 3: UserQuest and QuestStatus</strong></summary>

**Owner:** Daniel <br>
**Description:** UserQuest is one user's progress on one quest. Progress lives here instead of on SideQuest because SideQuest is the shared catalogue: a status stored there would change the quest for every user. QuestStatus is the enum of possible statuses.

**Instance variables:** username: String, questId: String, status: QuestStatus, startedAt: LocalDateTime, completedAt: LocalDateTime (null unless completed), cancelledAt: LocalDateTime (null unless cancelled)

**Constants:** MIN_MINUTES_BEFORE_COMPLETE = 10; QuestStatus values IN_PROGRESS, COMPLETED, CANCELLED

**Methods:** getters, isInProgress(), getLastUpdated(), meetsMinimumTime(now), minutesUntilCompletable(now), complete(now), cancel(now)

**Business rules:**

- "Not Started" means no UserQuest exists yet.
- The status only moves from IN_PROGRESS to COMPLETED, or from IN_PROGRESS to CANCELLED. complete and cancel throw IllegalStateException if the quest isn't in progress.
- A quest can only be completed at least MIN_MINUTES_BEFORE_COMPLETE minutes after it was started.

**Reason to change:** the rules for starting, completing, or cancelling a quest.

</details>

<details>
<summary><strong>Entity 4: Location</strong></summary>

**Owner:** Serena <br>
**Description:** One point on the Earth. It is the only class that knows how coordinates are checked and how distance is measured.

**Instance variables:** latitude: double, longitude: double (both final, so a Location never changes after it is created)

**Constants:** none

**Methods:** getters, distanceTo(other: Location): double, equals, hashCode

**Business rules:**

- Latitude must be between -90 and 90 and longitude between -180 and 180; otherwise the constructor throws IllegalArgumentException.
- distanceTo returns the distance in kilometres along the Earth's surface (haversine formula).

**Reason to change:** the way a position is represented, or the way distance is calculated.

</details>

<details>
<summary><strong>Entity 5: SearchArea</strong></summary>

**Owner:** Serena <br>
**Description:** A circle on the map: a centre and a radius. It holds the rule for what counts as "nearby".

**Instance variables:** centre: Location, radiusKm: double

**Constants:** MIN_RADIUS_KM = 0.5, MAX_RADIUS_KM = 10, DEFAULT_RADIUS_KM = 2

**Methods:** getters, distanceFromCentre(point: Location): double, contains(point: Location): boolean

**Business rules:**

- The centre cannot be null, and the radius must be between MIN_RADIUS_KM and MAX_RADIUS_KM; otherwise the constructor throws IllegalArgumentException.
- contains returns true when the point is at most radiusKm from the centre.

**Reason to change:** the rule for which quests count as nearby (for example, new radius limits).

</details>

<details>
<summary><strong>Entity 6: JournalEntry</strong></summary>

**Owner:** Pauline <br>
**Description:** A saved reflection, with an optional photo, for one side quest.

**Instance variables:** questId: String (the quest it belongs to, also used as the storage key), entry: String (the written reflection), photo: byte[] (one optional image as PNG bytes, or null when there is no photo)

**Constants:** none

**Methods:** JournalEntry(String questId, String entry, byte[] photo), getQuestId(), getEntry(), getPhoto()

**Business rules:**

- There is at most one entry per quest.
- The photo bytes are copied when the entry is created and again when getPhoto() is called, so the saved photo cannot be changed from outside.

**Reason to change:** the information a reflection holds.

</details>

<details>
<summary><strong>Entity 7: UserPreferences</strong></summary>

**Owner:** Joon <br>
**Description:** The answers a user gave in the questionnaire, used to rank recommended quests.

**Instance variables:** interests: List&lt;String&gt;, activityType: String, availableTime: String, budget: String

**Constants:** MAX_INTERESTS = 10, ACTIVITY_OPTIONS, TIME_OPTIONS, BUDGET_OPTIONS

**Methods:** getActivityType(), getAvailableTime(), getBudget(), getInterests(), setActivityType(String), setAvailableTime(String), setBudget(String), setInterests(List&lt;String&gt;)

**Business rules:**

- A user can choose at most MAX_INTERESTS interests; setInterests throws IllegalArgumentException for a longer list. The entity stores its own copy of the list, and getInterests() returns a copy that cannot be changed.
- activityType is indoor, outdoor or either, like SideQuest's isIndoor. A preference of either, or a quest that is either, always matches.
- availableTime and budget use the same codes as SideQuest's expectedTime and budget, so a quest's value and the user's limit can be compared directly.
- TIME_OPTIONS and BUDGET_OPTIONS are ordered from smallest to largest, so a quest fits when its time and budget are at or below the user's limits.
- A new UserPreferences is built from the questionnaire answers each time the use case runs. It is not saved.

**Reason to change:** the questions the questionnaire asks, or the options offered for time and budget.

</details>

[Back to top](#linked-out)

---

## Implementation Notes

How each use case is built, for readers who want the class names. The use cases above describe what the app does; this section describes how.

<details>
<summary><strong>Use Case 1: Profile (Lucy)</strong></summary>

- Accounts are saved in `src/main/resources/database/users.csv` with username, password, EXP, and profile picture path.
- `SetProfilePictureInteractor` checks that a user is logged in and a picture was chosen, sets the path on the `User`, and saves it through `SetProfilePictureUserDataAccessInterface`.
- `FileUserDataAccessObject` implements that interface: it updates the user in memory and rewrites `users.csv`.
- `SetProfilePictureController` and `SetProfilePicturePresenter` connect the use case to `SetProfilePictureViewModel`.
- `ProfileCardBinder` listens to the View Profile and Set Profile Picture view models and calls `HomePageView.setAvatar()`, so the profile card's placeholders are replaced with real data.
- `AppBuilder.connectProfileCard()` creates and wires these classes.

</details>

<details>
<summary><strong>Use Case 2: Progress (Daniel)</strong></summary>

- Quest progress is saved per user in `~/.linkedout/user-quests.csv` by `FileUserQuestDataAccessObject`.
- `AcceptQuestInteractor`, `CompleteQuestInteractor`, `CancelQuestInteractor`, and `ViewDashboardInteractor` each run one use case and report through their own output boundary.
- The interactors take a `Clock`, so the 10-minute and 5-per-day rules can be tested with a fixed time (`TestClock`).
- `HomeCurrentQuestsBinder` fills the Home page's Current Quests from `DashboardViewModel`, and `QuestHistoryView` shows the History page.
- The Map, the Home page, and the Recommended page each get their own Accept Quest presenter and view model, so each page shows the result where the user clicked.

</details>

<details>
<summary><strong>Use Case 3: Create a Journal Entry (Pauline)</strong></summary>

- `JournalEntryInteractor` loads and saves entries through `JournalEntryInputBoundary` and `JournalEntryDataAccessInterface`.
- `JournalEntryStorage` saves entries in `~/.linkedout/journal/`, in a separate folder for each account, keyed by quest ID.
- `JournalEntryController` connects the editor to the use case. `JournalView` provides the "View Entry" action, `JournalEntryView` handles editing and the save prompt, and `JournalPanel` handles switching screens and error messages.
- The Journal uses Isaac's quest catalogue for quest IDs and names, and Daniel's quest progress to group quests by status.

</details>

<details>
<summary><strong>Use Case 4: Find a Nearby Side Quest on the Map (Serena)</strong></summary>

- `FindNearbyQuestsInteractor` reads the user's location through `UserLocationDataAccessInterface` and the quests through `QuestLocationDataAccessInterface`, keeps the ones inside a `SearchArea`, and sends them to `FindNearbyQuestsOutputBoundary`.
- `DefaultUserLocationDataAccess` returns the fixed U of T St. George location. A real GPS source would be a new class behind the same interface, with no change to the interactor.
- `FileQuestLocationDataAccess` is an Adapter: it turns the shared quest catalogue into the narrow interface the map needs, so the catalogue's storage class doesn't know about the map.
- `FindNearbyQuestsPresenter` turns the output data into plain numbers and display strings in `FindNearbyQuestsViewModel`. The view model holds latitudes and longitudes as doubles, not `Location` entities, so the view does not depend on the entity layer.
- `MapView` is the only class that uses JXMapViewer2. "Start Quest" on the preview calls Daniel's Accept Quest controller.

</details>

<details>
<summary><strong>Use Case 5: Recommend Quests (Joon)</strong></summary>

- `RecommendInteractor` builds a `UserPreferences` from the questionnaire answers and asks `RecommendationEngine` to filter and score the quests.
- `RecommendQuestDataAccess` implements `QuestDataAccess`. It reads quests through `AvailableQuests`, which leaves out quests the user has in progress or has completed.
- `RecommendPresenter` fills `RecommendViewModel`, which `RecommendationView` and the Home page's `RecommendedCarouselBinder` both observe.
- `QuestionnaireView` collects the answers and calls `RecommendController`.

</details>

<details>
<summary><strong>Use Case 6: Add Side Quests (Isaac)</strong></summary>

- `AddSideQuestInteractor` validates the input, sorts the budget and time into categories, and saves the quest through `AddSideQuestDataAccessInterface`.
- `SideQuestDataAccessObject` stores all side quests, both default and custom, in `src/main/resources/database/add-side-quest.csv`, and gives each new quest the next available ID.
- `AddSideQuestController` and `AddSideQuestPresenter` connect `AddSideQuestView` to the use case. `LocationPicker` lets the user choose the quest's location on the map.
- The quest catalogue is shared with the rest of the app: the Journal uses it for quest IDs and names, and Progress, Map, and Recommendations read quests from it.

</details>

[Back to top](#linked-out)

---

## API Usage

<details>
<summary><strong>OpenStreetMap tiles (Use Case 4: Map)</strong></summary>

- **API:** OpenStreetMap tile server (web API), drawn with the JXMapViewer2 library.
- **Documentation:** [OSM tile usage policy](https://operations.osmfoundation.org/policies/tiles/), [JXMapViewer2](https://github.com/msteiger/jxmapviewer2)
- **How it is used:** The Map page downloads 256x256 map images from `https://tile.openstreetmap.org/{zoom}/{x}/{y}.png` for the area around the user. JXMapViewer2 (a Swing library, not a web API) requests those tiles, caches them on disk in `~/.linkedout/tile-cache`, and draws them. Only the `view` layer uses the library; the rest of the app works with its own `Location` entity. If tiles cannot be downloaded, the map shows a blank background and the "you are here" marker and pins are still drawn.

</details>

<details>
<summary><strong>LanguageTool (Use Case 3: Journal spell check)</strong></summary>

- **API:** LanguageTool embedded Java API.
- **Documentation:** [LanguageTool Java API](https://dev.languagetool.org/java-api)
- **How it is used:** When the user selects "Spell Check", `LanguageToolJournalSpellingGateway` calls `JLanguageTool.check(...)` with Canadian English rules. The Journal uses the returned text positions and suggested replacements to offer spelling corrections. Reflections are checked on the device. `LanguageToolJournalSpellingGatewayTest` checks that the checker finds `speling` at the correct position in a multi-line reflection and suggests `spelling`.

</details>

[Back to top](#linked-out)

---

## How to Run

### Requirements

- Java Development Kit (JDK) 11
- IntelliJ IDEA
- An internet connection for downloading Maven dependencies and OpenStreetMap tiles

### Run in IntelliJ IDEA

1. Clone or download the repository.
2. In IntelliJ IDEA, open the project folder containing `pom.xml` and let IntelliJ import the Maven dependencies.
3. Go to **File > Project Structure > Project** and select **JDK 11** as the Project SDK.
4. Open `src/main/java/app/Main.java` and click the green **Run** arrow next to `main`.
5. When the app opens, click **Sign up** to create an account with a unique username, then log in to reach the Home page.

If the app cannot find its data files, go to **Run > Edit Configurations** and set the working directory to the project folder containing `pom.xml`.

### Where data is saved

| Data | File |
|------|------|
| Accounts (username, password, EXP, profile picture) | `src/main/resources/database/users.csv` |
| Quest catalogue (default and custom quests) | `src/main/resources/database/add-side-quest.csv` |
| Quest progress for each user | `~/.linkedout/user-quests.csv` |
| Journal entries | `~/.linkedout/journal/` |
| Map tile cache | `~/.linkedout/tile-cache/` |

### Run the tests and CheckStyle

- Tests: `mvn test`
- CheckStyle (Google Java Style): `mvn checkstyle:check`

[Back to top](#linked-out)
