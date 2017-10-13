* Participating Actors
    * Habit Editor.
* Goal
    * Modify an existing habit.
* Triggers
    * Habit Editor clicks the edit button when in the View Habit Screen.
* Precondition
    * Habit Editor must be viewing the particular habit details screen.
* Postcondition
    * On success, the habit is edited, return to main screen.
* Basic Flow
    1. Habit editor clicks on edit habit.
    2. App prompts Habit creator to modify a habit title, start date, and habit reason
    3. Habit editor optionally enters a new habit title, start date, and habit reason
    4. Habit editor optionally selects the days in which the habit will occur
    5. Habit editor clicks Save button.
    6. App returns user to main screen.  

* Exceptions
    * If the title is greater than 20 characters, and/or the habit reason is more than 30 characters the app displays a warning message
    * App returns to step 2, and keeps the old title.
    * If the Habit editor selects an illegal value for a day the app displays a warning message
    * App returns to step 2, and keeps the old date.