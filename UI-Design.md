## This is the high level overview of the fitness application

### 1. General Overview
- The user will log in as an existing user or create a new account, then log in.
- Creating the account is done by simply entering first name, last name, age and gender.
- Logging in is done by entering the first name and last name. 
- The user will select one item from a list of options: `Start a new workout session`, `Workouts`,`Engagement and activity records` and`Quit`.

### 2. Menu Structures
- The menu will be interactive, allowing the user to use the arrow keys to move between options to make selections.
<img width="253" alt="Screenshot 2025-04-01 at 11 31 54" src="https://github.com/user-attachments/assets/44eb9f46-72bb-4ace-8dc3-1f0495c49907" />

- Sub menus will be included based on the selection as applicable.

### 3. Prompts and Data Entry

A)
- `Start a new workout session` will allow users to choose from their workout plan to begin.
- The option to add a new workout plan will be available to all users, but will be required for new users.
- Select `Start workout` or `Return`. The latter takes user back to the main menu.
- Select `End workout`

B) 
`Workouts` allows the user make changes to their plan.
- Choosing `Add a new workout`:
     1. Choose workout goal(s) (multiselection).

     Workout goals include **weight loss, increase total workout time, burn more calories,** etc.
     When a goal is selected, a list of options will appear to prompt the user to enter pertinent information to track progress such as 
     **current weight, current height, previous total workout time** and **goal weight**. 

     2. Click to view changes, edit changes, save or return to main menu. 
     3. Choose workout(s) from a list of system-generated workouts (multiselection).
     4. Save options or modify selections, then save.
     5. Or return to previous menu to cancel changes.
     6. Or quit the program.



- Choosing `modify workout`:
     1. Choose the workout plan to modify.
     2. Select the plan details to edit:

     Example: `Leg day`

       - Edit sets (e.g. 2 )
       - Edit reps (e.g. 3)
       - Edit goal (e.g. 20 minutes per session)
       - Return to previous menu
     3. Example `edit sets`:

       >>> Enter preferred number of sets: _
     4. Save changes
     5. Return to previous menu or quit.

C) `Engagement and Activity Records` will allow users view their progress as intuitive graphs, and will also display fun badges and streaks.

### 4. Output and Display
   1. View progress reports can show reports in graphical or tabular representations.

<img width="321" alt="Screenshot 2025-04-01 at 13 11 50" src="https://github.com/user-attachments/assets/24720128-940e-4a25-81f7-76b3f79df96c" />

  2. Intuitive achievement badges

<img width="248" alt="Screenshot 2025-04-01 at 13 23 59" src="https://github.com/user-attachments/assets/6edb5096-6bcd-476a-969d-c8a5aba7e697" />


### 5. Error Handling
The program will primarily use menu selections for user interaction to minimize errors associated with manual input. However, with data entry options such as editing the number of sets and entering the goal weight, an error will prompt the user to retry, while explaining the reason for the error and the expected value to increase the chances of a successful future attempt. 

`>>> Sorry, please try again. You entered "{input}" but the expected value should be a number between 1 and 30. `






     

