Tutors will see an extra item in the menu for visiting the Users page.
On the users page a tutor can manage all user accounts
of the Javascript Examiner.
The account settings of a user can be changed,
new users can be added and existing users can be deleted.
You can edit a user by clicking on the edit icon
next to the email address of a user.
You can delete a user by first gonig to the edit page,
and then clicking on the `DELETE USER` button.

![Edit user](https://raw.githubusercontent.com/wiki/Slotkenov/javascript-examiner/images/user-edit.jpg)

# Default users
On a fresh install two users are available: `tutor` and `student`.
These names will function as their email address and their password.
So the student user will have `student` as email address
(which isn't an email address, I know)
and `student` as password.
Same goes for the tutor user.

# Email address
Each user is identified by it's email address.
The email address will not be verified
and therefore it could be any string of characters.
The email address will be used however
to send the user an email to (re)set his or her password.

# Reset password
For an existing user a password reset can be requested
by checking the appropriate checkbox.
Upon saving the user, he or she will receive an email
with a link to a page in the app to reset his or her password.

New users will receive such an email as well when their account is created.
They will be able to choose a password after which they will be able to log in.

#Roles
A user can have two different roles: `student` and `tutor`.
At the moment only the tutor role has a concrete meaning
inside the application.
A tutor needs the `tutor` role to be able to manage exercises and users.
The `student` role does not have any functional impact
in the current version of the application.
