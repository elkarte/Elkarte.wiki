[**DEVELOPER DOCUMENTATION**](<Tech Home>) > [**IS_ACTIVATED**](is_activated)
# is_activated Variable
This variable holds various numerical values based on the current  user activation status.  The values to meanings are as follows:
* __0__ - waiting for email activation
* __1__ - activated
* __2__ - waiting email activation after email change
* __3__ - waiting for admin approval
* __4__ - waiting for deletion
* __5__ - pending COPPA

If a user has been **banned**, the above values are incremented by 10
* +10 for banned users
