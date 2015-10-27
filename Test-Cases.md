##Test case 1.1, Register new user
Register a new login with incorrect credentials
###Input
* Press `Register a new user`
* Press `Register`
###Output
* Error messages complaining about incorrect username and password are shown

##Test case 1.2, Register new user
Register a new login with existing username and incorrect password
###Input
* Press `Register a new user`
* Choose `Admin` as username
* Fill in a password but don't repeat it
* Press `Register`
###Output
* Error messages complaining about existing username and passwords that do not match are shown

##Test case 1.3, Register new user
Register a new login with correct credentials
###Input
* Press `Register a new user`
* Choose a username that is at least three (3) characters
* Choose a password longer that is at least six (6) characters
* Repeat password
* Press `Register`
###Output
* Page redirects to front page 
* Message that confirms successful registration displays
* Chosen username is pre-filled
Refreshing the page removes the success message