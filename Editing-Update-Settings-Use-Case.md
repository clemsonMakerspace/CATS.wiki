#Update Settings for Web Administration#

## Actors

* Admin

##Preconditions

* Admin has been authenticated.

##Postconditions

* Updates to the settings have been saved

##Main Success Scenario
1. Admin requests to update settings.

2. System displays list of user profiles.

3. Admin selects a user profile and requests to edit the user’s profile.

4. System displays user profile contents.

5. Admin updates username, PIN, and/or restriction level details, or other contents and requests to save changes.

6. System validates entry, saves the settings, and displays the list of user profiles.

_Steps 3-6 repeat until the admin is finished._

##Extensions

**3a**. Admin requests to create a new user profile: