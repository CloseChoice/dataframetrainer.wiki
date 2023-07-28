The flow is different if the user is logged in. If we have a logged users, we can check their data in the DB, if not we return random challenges for now.

For the future: Users which are not logged in should initialized with a guest entry in the db and just handled as normal users, where their elo can change etc. If they decide to sign up, just change their username. Of course all of their data will be lost if they close the dataframetrainer window.

![get_next_challenge](https://github.com/CloseChoice/dataframetrainer/assets/31857876/918a6b2f-e298-492a-88aa-962c8952f770)
