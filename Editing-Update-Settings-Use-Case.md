# Update Settings for Web Administration#

## Actors

* Admin

## Preconditions

* Admin has been authenticated.

## Postconditions

* Updates to the settings have been saved

## Main Success Scenario
1. Admin requests to update settings.

2. System displays list of user profiles.

3. Admin selects a user profile and requests to edit the user’s profile.

4. System displays user profile contents.

5. Admin updates username, PIN, and/or restriction level details, or other contents and requests to save changes.

6. System validates entry, saves the settings, and displays the list of user profiles.

_Steps 3-6 repeat until the admin is finished._

## Extensions

**1a**. Admin selects user profile and requests to delete the profile:

  1. System requests confirmation.

  2. Admin confirms deletion.

    a.Admin cancels deletion:

        1.System does not delete the profile.

  3. System deletes profile.


**2a**. Admin requests to create a new user profile:

  1. System requests details.

  2. Admin supplies credentials and requests to apply changes.

    a. Admin cancels creation:

         1.System does not save changes

 3. System validates entry, saves the settings, and displays the list of user profiles.

    a. System detects invalid entry:

        1.System does not save the changes, reports error, and requests admin to correct the problem.

**3a**. Admin cancels update:
  1. System does not save changes.

**4a**. System detects invalid data:
  1. System does not save the changes, reports error, and requests user to correct the problem.

Return [Home](https://github.com/clemsonMakerspace/CATS/wiki)