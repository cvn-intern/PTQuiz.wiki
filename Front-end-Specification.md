# Login
## Term
User not logged in
## Login screen
![Login screen](https://lh6.googleusercontent.com/iXQYWwMdbaOXi2ULkyooUozx6nq5SaLFzjbgE6ZKWMWxGHjaCgogR04p6NMk_MvQtt8Wj4IS7WJp2uYVF-aHzjW4IeMY1F5faG1LlwCou1lRM6ostV8fa0kBhivCl2z4SAWIQ9JGkwuq5E7-XBiOKdw)
## Summary
User want to use functions in PTQuiz
## Item description
* Item-1: OAuth Login
* Item-2: Email Input 
* Item-3: Password Input 
* Item-4: Login Button
* Item-5: Forgot password function
* Item-6: Sign In
## Operation
* If user want to use OAuth to login : 
  * User click Item-1 is login by Google or FaceBook
* If user want to use Email and Password to login:
  * User input email into Item-2
  * User input password into Item-3
  * User click Login Button to login
  * System show landing page when user login
* When user not have account, user click Item-6, and system forward to Sign In screen
* When user forgot password:
  * User click Item-5
  * System show Forgot password screen
## Note
When user input wrong email or password, show wrong email or password message

***

# Sign Up
## Term
User doesn’t have account
## Sign up screen
![Sign up screen](https://lh5.googleusercontent.com/cHbogSfW0DJe1Ng283C57EXDIggzZcIn25qQcdjMcSPQhrO9SBogVWUVi75Mw9qufDn5Ba2DrZoSbZo5mL8QbGHIkR0ct15UBtn_kkCscMDamPgG6ujQSOYzT4FxoK2zui0FBcOl-nE9FL_yBE47i_Q)
## Summary
User want to have account and  use functions in PTQuizz
## Item description
* Item-1: Username input
* Item-2: Email input
* Item-3: PIN input
* Item-4: Password Input 
* Item-5: Confirm password Input
* Item-6: Sign Up button
* Item-7: Login
## Operation
* If user doesn’t have account:
  * User input username into Item-1
  * User input Email into Item-2
  * User input Password into Item-4
  * User input Confirm Password into item-5
* User click Item-6 to register account
* If user have account:
  * User click Item-6
  * System show Login screen
## Note
When user input password and confirm password, if they not match, show password and confirm password is not match  message

***

# Edit Profile
## Term
User logged in
## Edit Profile screen
![Edit profile screen](https://lh5.googleusercontent.com/N1Ci5eCPpTAva_HCRcTHGU3JB8NKLtLopN-8ou6P_1IcPMY4FpfRdULZJvCac-X_7TFYtyszzRvSLA4QHEVbrmiaZP0o6IiBXq0P24rl_V-vZpQ5HFLmF0zbwl-TsUGc3bdmkLOuU8wIyL-Pk835HwE)
## Summary
When user created account, they can edit their profile
## Items description
* Item-1: Edit Profile button
* Item-2: Avatar User Picture
* Item-3: Username field
* Item-4: Display Name field
* Item-5: Email field
* Item-6: Save changes button
* Item-7: Cancel button
## Operations
* When on the Edit Profile page, users have the ability to alter their avatar by clicking on Item-2. 
* Other details such as Username (Item-3), Full Name (Item-4), and Email (Item-5) can also be modified by entering new values in the corresponding fields.
* If Item-6 is clicked:
  * If any of Item-3, Item-4, or Item-5 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
  * If the entered email does not conform to the proper format, an error message "Email is invalid" will be shown.
  * If all cases are valid, new changes will be saved into the system.
* If Item-7 is clicked, any modifications made to the input fields will be disregarded and will not be saved.

***

# Change User Password
## Term: 
User logged in
## Change User Password screen
![Change user password screen](https://lh4.googleusercontent.com/24gNnq3M8dHn6fBdqBMUylqUfi_tT9QjlWY1crespWeRgY6xdCN_FRJtahYO9obYgcCeNQlEcDA28wZW2WRD4GcaDQOuCFtuGo2g2DhkyaCTuWDxkKhRKU2jcI7_ByDFulcxL-aPGbXA1yRIZt1jRMQ)
## Summary: 
When users created an account, they can change their password and PIN for reset the password.
## Items description:
* Item-1: Change password button
* Item-2: PIN field
* Item-3: Old password field
* Item-4: New password field
* Item-5: Confirm new password field
* Item-6: Save changes button
* Item-7: Cancel button
## Operations:
* When on the Change password page, users have the ability to alter their PIN by entering new values in the item-2. PIN will be used for resetting the password when the user forgot the password.
* If item-3, item-4 or item-5 are changed:
  * If any of Item-3, Item-4, or Item-5 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
  * If the entered item-4 and item-5 are not the same, an error message "New password and confirm new password must be the same!" will be shown.
* If Item-6 is clicked:
  * If new value in item-3 doesn’t match with the old password which is stored in the database, an error message “Old password is wrong” will be shown.
  * If all cases are valid, new changes will be saved into the system.
* If Item-7 is clicked, any modifications made to the input fields will be disregarded and will not be saved.


***

# Forgot Password
## Term: 
User not logged in
## Forgot Password
![Forgot Password](https://lh6.googleusercontent.com/4wUbndNEZTcZTxeANa4ldU6zyDNDlm6_V3iQ-if4fI92J_c-PBUgn80H7dxQR7NFEU084LTKZV3_rMq_iPUC_bGfwz09I7VkAjBHJfxz7asc5_WayAE-JkqS6Jo8-5rKB8Q7TL05sbJGqM2a9RXx1rw)
## Summary: 
User forgot password and wants to reset password
## Items description:
* Item-1: User’s email input field
* Item-2: Send button
* Item-3: Login button
## Operations:
* When item-1 is filled:
  * If iem-1 is left blank, an error message will be displayed indicating that email field cannot be left empty.
  * If the entered item-1 is invalid format of email, an error message "Invalid email" will be shown.
* If the item-2 is clicked, system will send the recover password link into this email.
* If Item-3 is clicked, system will redirect into login page.


***

# Reset new Password
## Term: 
User not logged in
## Reset new Password screen
![Reset new Password](https://lh3.googleusercontent.com/Le5n9Y3p-lWYPdzWejpCF9hQrfeTID022yLJBloap90Xt1zDTE5K5_RwPTyqGld4v4FpTxlD1-OJc8D6lhgLOlrX3HeZktbjW7dO0Nae7YSd5BhEqCiytSvswPi6BmPVpERYbS5xmiVdlFSrVdZ8Iyc)
## Summary: 
User forgot password and wants to reset password by input new password
## Items description:
* Item-1: New password
* Item-2: Confirm new password
* Item-3: Send button

## Operations:
* If any of Item-1, Item-2 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
* If the entered item-1 and item-2 are not the same, an error message "New password and confirm new password must be the same!" will be shown.
* If Item-3 is clicked:
  * If all cases are valid, new changes will be saved into the system.


***

# Landing Page
## Term: 
User logged in
## Landing Page screen
![Landing Page screen](https://lh4.googleusercontent.com/yeym7KNyYYFTVxknT3hrLbjEGQk1X6mwomGe_kiwYbiwISXb3LJcZckeie5-KMUGnfwlDyU9GBt_SLl5P_kL2rKyj6M9kK2lgv476LdP9Ghn-e33qrsui1WXi5NMAO1mc8yT9asd2JyQam7BiAJ5Ma4)
## Summary: 
The home page is the main entry point of a website, providing an overview and navigation to different sections and content.
## Items description:
* Item-1: Home page button
* Item-2: Discovery button
* Item-3: Dashboard button
* Item-4: Login button
* Item-5: Play game button
* Item-6: Create Quizzes button
* Item-7: About Us button
* Item-8: Careers button
* Item-9: FAQs button
* Item-10: Contact us button 

## Operations:
* When item-1 is clicked, it will reload the home page (because you are in home page now)
* When item-2 is clicked, it will redirect into the discovery page (where you can see the public quizzes)
* When item-3 is clicked, it will redirect into the user’s dashboard page
* When item-4 is clicked, it will redirect into the login page
* When item-5 is clicked, it will redirect into the play game page (where you can choose the public quiz and play this game in single mode)
* When item-6 is clicked, it will redirect into the create quizzes page
* When item-7 is clicked, it will redirect into the about us page
* When item-8 is clicked, it will redirect into the careers page
* When item-9 is clicked, it will redirect into the FAQs page
Each entity within item-10, when clicked, directs you to the respective PTQuiz social network page


***

# Discovery
## Term: 
User  logged in
## Discovery screen
![Discovery screen 1](https://lh5.googleusercontent.com/2xsSL2JwNvartqFnqkSQqhiRFzz0Z9qIZnyMNmQca9LaBDoAgSNiI4Vvif6N9-hf4mGT1gQVqZAriq3za9RE2oRGLUtugwWrHlYBiugJqnCd-nHvS6stZsh6S8ZQJJRxd5mWXwPsTkUm8IQ48rOybbM)
![Discovery screen 2](https://lh6.googleusercontent.com/DJTLBPgKQYL9AlnqAaRY3WdPRj3cLgCwscNE3TF3NeeDjGDb5jtHumhpKH34LixYBELhWFZQpx-ajqt-1WUS2IizvmiRAdrJgrPdrC6nnG0KhjFP9pvQH1eq1KWuGCPvPY8U1Y2sWHCkhUS7lDh0N6E)
## Summary: 
User wants to view public Quizzes of other user
## Items description:
* Item-1: Search
* Item-2: Filter
* Item-3: Quizzes
* Item-4: Play button
* Item-5: Add to my library button
* Item-6: Categories of Filter

## Operations:
* If user wants to search Quizzes:
  * User click Item-1
  * User input name of Quizzes into Item-1
  * System show Quizzes have name match input name entered
* If user wants to filer Quizzes by category, click item-2:
  * Item-2 will drop down and show categories
  * User selects category to filter in Item-6
  * System show Quizzes which match filter
* If user wants to play quizz alone, click item-4:
  * System show screen of Play Quizzes
* If user wants to add this Quizzes into their Library, click item-5:
  * System will add Quizzes into their library


***

# Library
## Term: 
User  logged in
## Library screen
![Library screen 1](https://lh3.googleusercontent.com/AJKEnvCjv-3eK7Jv7mrF6bvPBYKmTm2d7FUkTpWukYPHy9XjkoC3fh0TVoqEO5gfwQ50xFNuTODhufaotUItpvs0lP9IQ_R-5CELZhzlqR3xo385GD_v3wz8xvIG8Z1wGpMmdXQNuMi0rM87tFw167I)
![Library screen 2](https://lh6.googleusercontent.com/rzQXxN5s1atoN6Y4_CciQPPDUJQ6gcmwWPiqBFoLJgBte0zrxo9ud-FUUOtODQNEQWQeKP5rMdeESZoEF_QLeAQjEQZg78AVBMIePFflmjB7D5coH98CPFHWOq6WHDc7PYfJMsfft79GcyzDmEzfMU0)
## Summary: 
User wants to view their library which have quizzes
## Items description:
* Item-1: Library
* Item-2: Search
* Item-3: Sort
* Item-4: Create Quizzes
* Item-5: Quizzes
* Item-6: Edit Quizzes
* Item-7: Start Quizzes

## Operations:
* If user wants to view their library, user click Item-1
  * if their library have not Quizzes, screen is screen 1
  * if their library have not Quizzes, screen is screen 2
* If user wants to search Quizzes:
  * User click Item-2
  * User input name of Quizzes into Item-2
  * System show Quizzes have name match input name entered
* If user wants to sort Quizzes by date created, click item-3:
  * When the arrow is pointing down, the system sorts from first to last created date
  * when the arrow is pointing up, the system sorts from last to first created date
* If user wants to create questions for Quizzes, click item-4:
  * System show screen of Create questions
* If user wants to edit infor and questions in Quizzes, user clicks item-6:
  * System show screen of Edit questions
* If user want to start Host game in Quizzes, user clicks item-7:
  * System show screen of Host game


***

# Info quizzes
## Term: 
User logged in
## Info quizzes screen
![Info quizzes screen](https://lh5.googleusercontent.com/GntXAio6-wTw5gPzkvD93oc7iUpn5VVmaQs_jfgfPIYJnXhVJccMZ0A7LoIaWdEcJeZnAEj100_mVrSFxUkc1atu64aoCNaXh9fefQK6FO47nctRKEfvdci6m9j-afa5PsXl4qdvtssv6FPQkTO5xKQ)
## Summary: 
When user create a quiz, they can get quiz info or edit it.
## Items description:
* Item-1: Title Quizzes input field
* Item-2: Time input filed
* Item-3: Category input field
* Item-4: Level input field
* Item-5: End data datetime input field
* Item-6: Thumbnail image filed
* Item-7: Cancel button
* Item-8: Save button

## Operations:
* When item-1 or item-3 is changed:
  * The value must be not null
* Users can change the value in item-2, item-4, item-5, item-6:
  * The value in item-2 must be a number
  * The value in item-6 must be datetime format 
* If Item-7 is clicked, any modifications made to the input fields will be disregarded and will not be saved.
* If Item-8 is clicked:
  * If all cases are valid, new changes will be saved into the system.


***

# Create question
## Term: 
User logged in
## Create question screen
![Create question screen](https://lh5.googleusercontent.com/3h82TT1ZOr6M9dmKC6HX1xAvOJ1_yV-iTzs3m4fcrx-gpISy79rP8aFuDHsjT5uTIAd4Qa1dY6l_BGrUuBHi30rm2HXZg_HYtYf7bOdRVW23Sw3Bk61vuhPmz7Ik6G1_XDsHxsHr8BTpHZx2Ow_RJuM)
## Summary: 
User wants to create new questions for Quizzes
## Items description:
* Item-1: Change type question button 
* Item-2: Change infor quizzes button
* Item-3: Add media/audio input field
* Item-4: Question input field
* Item-5: Answers input filed
* Item-6: Add new question button
* Item-7: Save button

## Operations:
* Clicking the item-1 allows users to modify the type of the question.
* The item-2 enables user to update the information of the existing quizzes.
* The item-3 allows user to incorporate additional multimedia elements or audio content to the question.
* The item-4 is where user can enter or modify the text of a question.
* The item-5 is designed for entering or editing the options for a question.
* Clicking the item-6 button creates a new blank question field for user to fill in.
* The item-7 button commits any changes made, ensuring user’s updates are securely stored.


***

# Waiting ( Participant )
## Term: 
User logged in
## Waiting ( Participant ) screen
![Waiting ( Participant ) screen](https://lh3.googleusercontent.com/heKn_ijCXOUlML3JGV3kHd2qDErxySHo_OsYVGqK1PrQ4g2db2P2-ob0mz7dzoqHd2x0TrPCU6WtNYoYZV9Z-J_w3uF0W5vyr3z7hg3yoiCrEghl5J1Q8ftKXh0aJtOsA--gmLQ1k9CZ1_pIOf9OrOs)
## Summary: 
After user joins game of another, system show screen of waiting game, which include other players
## Items description:

## Operations:


***

# Waiting ( Host user )
## Term: 
User logged in and host game
## Waiting ( Host user ) screen
![Waiting ( Host user ) screen](https://lh3.googleusercontent.com/7txz_IcbNKiMM4ZdPzb2PFbmyIx2qhIrquQXJBtDwKkkeEBsVm0W-dPu1u9U-rURb0XAYa4yXKND3zWU2xjPCRKryAEi1zL2RGe0J6HfbKd4MAxzNMb5Q2knZCKhilCkzf8W0Nrbaj3IBDsJCSVzABs)
## Summary: 
After user host game, system show screen of waiting game, which include other players
## Items description:
* Item-1: Start game button
* Item-2: Link of game
* Item-3: QR of game
* Item-4: Kick user
* Item-5: End game button

## Operations:
* User wants to start game, click item-1, system show screen of Playing
* If host wants to kick a user, click Item-4, that user will not allow play game
* If user wants to end game, click item-5, system will go out to Home page


***

# Playing game (user)
## Term: 
User logged in
##  Playing game (user) screen
![ Playing game (user) screen](https://lh5.googleusercontent.com/1T1VL3TWkFVzWfG8d_p7W6GrKyROZtFpXTL40q98agSyQUInptUeDQqqNHJ6jaAgsyZAogXh74iNicHylH3NgHVf4KwF8aXX90H7JTk22atgAupY53dBwbQCqlxViMndIAnHR1fLJ5JUba9HIX65FFM)
## Summary: 
User joined game of another and play game
## Items description:
* Item-1: Process quiz (number of question alreadly done, number of question remaining)
* Item-2: Timespan countdown
* Item-3: Question data text field
* Item-4: Answers data field

## Operations:
* The item-1 display informs you of the number of questions you've already completed and the number of questions remaining in the current quiz.
* The item-2 shows the remaining time you have left to complete the quiz.
* The item-3 displays the current question you need to answer.
* The item-4 shows the answer options for the current question.


***

# Playing game (host)
## Term: 
User logged in
## Playing game (host) screen
![Playing game (host) screen](https://lh4.googleusercontent.com/hk0Ja0n8xJBweyXPl1vCbg1wwQ1IqtaxIy4lt2jx_wiabhXI-PkfTWN8dereTDnoaX23nFmvgctYAJKCYQbCURZwOhcMxiJAneAgNc_j3s-JiR4DhtUZ2aBp0c5-D0HDYlgT_d-XLP2geL0L6UY3JQY)
## Summary: 
User host game and manage the game
## Items description:
* Item-1: Process quiz (number of question alreadly done, number of question remaining)
* Item-2: Timespan countdown
* Item-3: Question data text field
* Item-4: Answers data field
* Item-5: End game button
* Item-6: Next question button

## Operations:


***

# End game( participant )
## Term: 
User logged in and join game of another
## End game( participant ) screen
![End game( participant ) screen](https://lh3.googleusercontent.com/GOo_pRYldt9835EWAOxZOaJ8ZXudBLAyAVTz38RnBj9mc-ERTWKocvwtZjVAd6EMFqq8MDziEnmE2dDxdUIt5RrgBz3mByVJvlKj51DnFUZrdhB5uO8bdbd5HcVwg_T-9VIL76oZ8L_jggTETpXwGV4)
## Summary: 
After end game, system will show screen include rank and score of user

## Items description:
* Item-1: Exit game button
## Operations:
* If user wants to exit screen of end game, click item-1, system will go out to Home page



***

# End game( Host user)
## Term: 
User logged in
## End game( Host user) screen
![End game( Host user) screen](https://lh5.googleusercontent.com/P1S-t0Q7X0PLj9c1vHndHaKakZyrrg7E8kTIX-rDW-oACJ8EPBd_jHHChwc0F36hGA0YZKOWCpyy8uTUiDhC5PnHXy1R1HxTcLGLxXDjdHomvx6873YHwICymaRNYsG8IuymHBpCnIK9e2tmEg5WIG4)
## Summary: 
After end game, system show screen of end game, which include rank and score of all players, and top 3 user
## Items description:
* Item-1: Exit button
## Operations:
* If user wants to exit screen of end game, click item-1, system will go out to Home page

***

