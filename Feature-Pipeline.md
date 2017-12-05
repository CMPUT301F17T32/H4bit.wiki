## Planned features for the "future"
- HabitEvents can have videos
- A more reliable elasticSearch server during peak hours
- Microtransactions and lootboxes
  - Contact EA for help??
- Facebook integration
- Twitch.tv habit livestreaming integration
- AutoHabit feature, app will force you to do the habit automatically

## Planned features for version 1 (Project part 5)
- Working elasticSearch database (Complete)  
- Working GeoLocation/mapping features (Complete)
  - Working current location, and nearest habits (complete)
- Working social networking features, such as following, requests, followers (Complete)
- General Polish, improved application/user "flow" (Complete)
- Documentation with javadoc (Complete)



## Planned features for version 0 (Project part 4)

*User stories taken directly from Project Specification, with the corresponding Use Cases*

**Use Case: AddHabit** *(November 2)*
* As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.
* As a participant, I want a habit to have a plan for what days of the week it should regularly occur.
* As a participant, I want a habit title to be no more than 20 characters and habit reason to be 
no more than 30 characters.

**Use Case: ViewHabit**  *(November 2)*
* As a participant, I want to view a given habit and its details.    

**Use Case: EditHabit**  *(November 2)*
* As a participant, I want to edit the details of a habit of mine.  

**Use Case: DeleteHabit** *(November 2)*
* As a participant, I want to delete a habit of mine.    

**Use Case: DoHabit** *(November 6)*
* As a participant, I want to see what habits I need to do today.
* As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
* As a participant, I want to add a habit event to my habit history when I have done a habit as planned.

**Use Case: ViewHistory** *(November 10)*
* As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

**Use Case: EditHabitEvent** *(November 13)*
* As a participant, I want a habit event to have an optional comment of no more than 20 characters.   
* As a participant, I want a habit event to have an optional photograph to record what happened.  
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.  
* As a participant, I want to edit the details of a habit event of mine.  

**Use Case: ViewHabitEvent** *(November 13)*
* As a participant, I want to view a given habit event and all its available details.  

**Use Case: DeleteHabitEvent** *(November 13)*
* As a participant, I want to delete a habit event of mine.    

**Use Case: CreateAccount** *(November 13)*
* As a participant, I want to be uniquely identifiable.  

## Planned features for version 1.1 (Project part 5)
*User stories taken directly from Project Specification, with the corresponding Use Cases*

**Case Use: SearchHabitHistory** *(November 18)*
* As a participant, I want to filter my habit history list to show only a particular type of habit.  
* As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.

**Use Case: SendFollowRequest** *(November 18)*
* As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.

**Use Case: AcceptFollowrRequest** *(November 18)*
* As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.  

**Use Case: ViewFollowedUserList** *(November 21)*
* As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.  

**Use Case: AttachLocation** *(November 25)*
* As a participant, I want to optionally attach my current location to a habit event.  

**Use Case: ViewHabitHistoryOnMap** *(November 28)*
* As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.  
* As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.
* As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.

**Other Features** *(December 4)*
* As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.
* Option to send push notifications for habit events.