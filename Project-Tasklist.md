# Task 1:
## General Chat room functionality: Establish communication between front end and back end
Messages from front end should be recieved and stored by back end. Messages being stored in back end should be retrieved and displayed on front end.
### (Front end) Text box and post button, send string and time data to backend. Display already posted messages/time on screen.
### (Back end) Recieve text and time data, store as pair in vector, send vector contents to front end to be displayed.

# Task 2:
## Account creation/login: Account needed to post content, accounts stored in map (unique email and password)
Account should take in email and password, only needed to post not required to view page and posts. Username is attached to message, generated from email.
### (Front end) Input prompts for email and password for both creation and login, attach username to post. 
### (Back end) Post button doesn't work unless logged In. if false prompt user to login or create account. Creation: if account already exists, prompt user to redirect to login, else add data to map. Login: if email exists in map, and password matches, enable post functionality

# Task 3:
## Email verification: user must verify email via code or link before account is created
Ensures accounted is being created by that person to prevent identity theft.
### (Front end) Work on visuals, add prompt to input code recieved in email.
### (Back end) Generate code, email code, if inputed code matches continue without account creation, if not cancel.

# Task 4:
## Email exclusivity: user must have UF email (check against uf email database)
Make website UF based. upload excel sheet of valid uf emails (can be generated through contact list on gatormail)
### (Front end) Work on visuals.
### (Back end) Creation failed if email is not valid, continue otherwise

# Task 5:
## Limited posted: maxPosts = numValidEmails/100
Lock to 1% of population.
### (Front end) Work on visuals, counter displaying things posted to max posts ratio.
### (Back end) Cap vector size to maxPosts

# Task 6:
## Daily refresh: wipe data at 12:00 am
Website refreshed every day
### (Front end) Work on visuals.
### (Back end) At specified time, clear vector contents.