-  [1. Login](#1-login)
-  [2. Sign Up](#2-sign-up)
-  [3. Edit Profile](#3-edit-profile)
-  [4. Change User Password](#4-change-user-password)
-  [5. Forgot Password](#5-forgot-password)
-  [6. Reset new Password](#6-reset-new-password)
-  [7. Landing Page](#7-landing-page)
-  [8. Discovery](#8-discovery)
-  [9. My quizzes](#9-my-quizzes)
-  [10. Info quizzes](#10-info-quizzes)
-  [11. Create question](#11-create-question)
-  [12. Waiting ( Participant )](#12-waiting--participant-)
-  [13. Waiting ( Host user )](#13-waiting--host-user-)
-  [14. Playing game (user)](#14-playing-game-user)
-  [15. Playing game (host)](#15-playing-game-host)
-  [16. End game( participant )](#16-end-game-participant-)
-  [17. End game( participant )](#17-end-game-participant-)
-  [18. End game( Play Quizzes user )](#18-end-game-play-quizzes-user-)
-  [19. End game( Host user)](#19-end-game-host-user)
-  [20. History](#20-history)

# 1. Login

## 1.1. Term

User not logged in

## 1.2. Login screen

![Login screen](https://cdn.discordapp.com/attachments/595169001533997066/1129259327966945280/Image20230714105257.png)

## 1.3. Summary

User want to use functions in PTQuiz

## 1.4. Item description

-  Item-1: Email Input
-  Item-2: Password Input
-  Item-3: OAuth Login
-  Item-4: Login Button
-  Item-5: Sign up Button
-  Item-6: Forgot password function

## 1.5. Operation

-  If user want to use OAuth to login :
   -  User click Item-1 is login by Google or FaceBook
-  If user want to use Email and Password to login:
   -  User input email into Item-1
   -  User input password into Item-2
   -  User click Login Button to login
   -  System show landing page when user login
-  When user not have account, user click Item-5, and system forward to Sign Up screen
-  When user forgot password:
   -  User click Item-6
   -  System show Forgot password screen

## 1.6. Note

When user input wrong email or password, show wrong email or password message

---

# 2. Sign Up

## 2.1. Term

User doesn’t have account

## 2.2. Sign up screen

![Sign up screen](https://lh5.googleusercontent.com/cHbogSfW0DJe1Ng283C57EXDIggzZcIn25qQcdjMcSPQhrO9SBogVWUVi75Mw9qufDn5Ba2DrZoSbZo5mL8QbGHIkR0ct15UBtn_kkCscMDamPgG6ujQSOYzT4FxoK2zui0FBcOl-nE9FL_yBE47i_Q)

## 2.3. Summary

User want to have account and use functions in PTQuizz

## 2.4. Item description

-  Item-1: Username input
-  Item-2: Email input
-  Item-3: Password Input
-  Item-4: Confirm password Input
-  Item-5: Sign Up button
-  Item-6: Login

## 2.5. Operation

-  If user doesn’t have account:
   -  User input username into Item-1
   -  User input Email into Item-2
   -  User input Password into Item-3
   -  User input Confirm Password into item-4
-  User click Item-6 to register account
-  If user have account:
   -  User click Item-6
   -  System show Login screen

## 2.6. Note

When user input password and confirm password, if they not match, show password and confirm password is not match message

---

# 3. Edit Profile

## 3.1. Term

User logged in

## 3.2. Edit Profile screen

![Edit profile screen](https://lh6.googleusercontent.com/RZWp7vVMqrR-gORyT2Qz_sPjPx1G0sr2JcjYzhFn_dRe1ORxljFNXqhTefvcrmmASWorD12nZmiUUPlIdEU2aImhkXppoMjge5v5XtPvVlmN1soePBEzx6nupmnj4vHEkW5zwQsYRFntmlAsBUzyirY)

## 3.3. Summary

When user created account, they can edit their profile

## 3.4. Items description

-  Item-1: Edit Profile button
-  Item-2: Avatar User Picture
-  Item-3: Username field
-  Item-4: Email field
-  Item-5: Display Name field
-  Item-6: Cancel Button
-  Item-7: Save Button

## 3.5. Operations

-  When on the Edit Profile page, users have the ability to alter their avatar by clicking on Item-2.
-  Users can't change their username and Email
-  User can change the Display Name in Item-5
-  If Item-6 is clicked, any modifications made to the input fields will be disregarded and will not be saved.
-  If Item-7 is clicked:
   -  If a Item-5 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
   -  If all cases are valid, new changes will be saved into the system.

---

# 4. Change User Password

## 4.1. Term:

User logged in

## 4.2. Change User Password screen

![Change user password screen](https://lh5.googleusercontent.com/lzRxFp5mz_4wD-lL4wkq8iWNGi5Kga6aqljN_9FyL3CRsdc2jnV24kWS8OwMKNU-BBLWGtDRTyYkRrzGw4Q6Awgnm6L1gnQW8HcTBQa-J2gGgQytwDrIPN3uaai2gHw3_tNivU7iPwdzHXo-iGtPHQA)

## 4.3. Summary:

When users created an account, they can change their password and PIN for reset the password.

## 4.4. Items description:

-  Item-1: Change password button
-  Item-2: Old password field
-  Item-3: New password field
-  Item-4: Confirm new password field
-  Item-5: Cancel button
-  Item-6: Save changes button

## 4.5. Operations:

-  If item-2, item-3 or item-4 are changed:
   -  If any of Item-2, Item-3, or Item-4 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
   -  If the entered item-3 and item-4 are not the same, an error message "New password and confirm new password must be the same!" will be shown.
-  If Item-5 is clicked, any modifications made to the input fields will be disregarded and will not be saved.
-  If Item-6 is clicked:
   -  If new value in item-2 doesn’t match with the old password which is stored in the database, an error message “Old password is wrong” will be shown.
   -  If all cases are valid, new changes will be saved into the system.

---

# 5. Forgot Password

## 5.1. Term:

User not logged in

## 5.2. Forgot Password

![Forgot Password](https://lh4.googleusercontent.com/fcU9uJc-YyHw_QsfIsZUpbBWlbnkxPMNdRYJxkhrLRGbLvBq7rCaa-0YK6QKOz4zqMGuQnb7PNCC1a7ZU_l9NpmEfd9sVPc3gC2Ifgch7QQ5zTzeHV3f4Z-CAeHLjdxDJ2NHeSWzm0zEnguD21qMbf8)

## 5.3. Summary:

User forgot password and wants to reset password

## 5.4. Items description:

-  Item-1: User’s email input field
-  Item-2: Send button
-  Item-3: Login button

## 5.5. Operations:

-  When item-1 is filled:
   -  If item-1 is left blank, an error message will be displayed indicating that email field cannot be left empty.
   -  If the entered item-1 is invalid format of email, an error message "Invalid email" will be shown.
-  If the item-2 is clicked, system will send the recover password link into this email.
-  If Item-3 is clicked, system will redirect into login page.

---

# 6. Reset new Password

## 6.1. Term:

User not logged in

## 6.2. Reset new Password screen

![Reset new Password](https://lh6.googleusercontent.com/vwYUW1HkWFsbJc-qsP11PgJv96WtPi9ZsotQjCkBx7G19jxAEkf_2l1S1XRvrdJDccqeSoQIfTl9Hhd-Biiv9qQNLXH2FXtzINoLbA3hg96cZN0LO-vQjsOHE-xnZuBIFdHJ_fxZx-X6HLMnWXfnBNo)

## 6.3. Summary:

User forgot password and wants to reset password by input new password

## 6.4. Items description:

-  Item-1: New password
-  Item-2: Confirm new password
-  Item-3: Send button

## 6.5. Operations:

-  If any of Item-1, Item-2 fields are left blank, an error message will be displayed indicating that these fields cannot be left empty.
-  If the entered item-1 and item-2 are not the same, an error message "New password and confirm new password must be the same!" will be shown.
-  If Item-3 is clicked:
   -  If all cases are valid, new changes will be saved into the system.

---

# 7. Landing Page

## 7.1. Term:

User logged in

## 7.2. Landing Page screen

![Landing Page screen](https://lh4.googleusercontent.com/yeym7KNyYYFTVxknT3hrLbjEGQk1X6mwomGe_kiwYbiwISXb3LJcZckeie5-KMUGnfwlDyU9GBt_SLl5P_kL2rKyj6M9kK2lgv476LdP9Ghn-e33qrsui1WXi5NMAO1mc8yT9asd2JyQam7BiAJ5Ma4)

## 7.3. Summary:

The home page is the main entry point of a website, providing an overview and navigation to different sections and content.

## 7.4. Items description:

-  Item-1: Home page button
-  Item-2: Discovery button
-  Item-3: Dashboard button
-  Item-4: Login button
-  Item-5: Play game button
-  Item-6: Create Quizzes button
-  Item-7: About Us button
-  Item-8: Careers button
-  Item-9: FAQs button
-  Item-10: Contact us button

## 7.5. Operations:

-  When item-1 is clicked, it will reload the home page (because you are in home page now)
-  When item-2 is clicked, it will redirect into the discovery page (where you can see the public quizzes)
-  When item-3 is clicked, it will redirect into the user’s dashboard page
-  When item-4 is clicked, it will redirect into the login page
-  When item-5 is clicked, it will redirect into the play game page (where you can choose the public quiz and play this game in single mode)
-  When item-6 is clicked, it will redirect into the create quizzes page
-  When item-7 is clicked, it will redirect into the about us page
-  When item-8 is clicked, it will redirect into the careers page
-  When item-9 is clicked, it will redirect into the FAQs page
   Each entity within item-10, when clicked, directs you to the respective PTQuiz social network page

---

# 8. Discovery

## 8.1. Term:

User logged in

## 8.2. Discovery screen

![Discovery screen ](https://lh5.googleusercontent.com/AMRO_WsRzgKB9lhdLUfSueS3Ebd2H5iwukEXJ-vaFdN-hwK1YQ5C5ya9MCnh44AOfphnoyNe5jVlAx8487YBAuYAltyYcPfH49vxjmBwLXNKX8IT7wxr-Xh4N5K1UfkeJzeZmPh0UyqLtCnXcbOqQV8?alr=yes)

## 8.3. Summary:

User wants to view public Quizzes of other user

## 8.4. Items description:

-  Item-1: Filter
-  Item-2: Add quiz
-  Item-3: Card quiz
-  Item-4: Play button
-  Item-5: Infor of quiz button

## 8.5. Operations:

-  Item-1 (Filter): This option allows the user to apply specific filters to refine the list of public quizzes they want to view. Filters might include categories
-  Item-2 (Add Quiz): Users can click this button to create and add their own quiz to the collection of public quizzes
-  Item-3 (Card Quiz): Each quiz is represented by a card that provides a summary of the quiz's title, category, and perhaps a brief description. Users can scroll through these cards to browse the available quizzes.
-  Item-4 (Play Button): Clicking on the play button of a specific quiz card starts the quiz for the user.
-  Item-5 (Info of Quiz Button): This button, when clicked, provides additional information about the selected quiz. It might include details such as the quiz creator's username, number of questions.

---

# 9. My quizzes

## 9.1. Term:

User logged in

## 9.2. My quizzes screen

![My quizzes screen ](https://lh6.googleusercontent.com/bsBZXl99K3Rvk9NfYAo2vY2ZC89m3IzYsI_vx7qthgeZl0DpG-8hs8qurusedG9T2Yd_eB3Vl-8Q14A3OboWGpDWi_MMrNAMkWQhhX9Heuei5OGWKEX-GWSuUnD2NAQgHmcOPo-arMaAwN6MmGYeArA)
![Sort](https://lh4.googleusercontent.com/PmVYKVcDH_Reiss4Ki8z-7StK11FpHHHDdX6QEI8pbPULs4TDQaSAegq0R7td-9-UdetWKFbV4CxkhzTmzgF4ITDcrU8pUpsNgfJhfu1A3EIiEid7l2D3AxqDNCqm8k_xjSSWapzjM6AxmJiV9PlOAg)

## 9.3. Summary:

User wants to view their library which have quizzes

## 9.4. Items description:

-  Item-1: Add quiz button
-  Item-2: Sort quiz button
-  Item-3: Quizzes
-  Item-4: Edit Quiz
-  Item-5: Delete quiz
-  Item-6: Start battle button
-  Item-7: Start room button
-  Item-8: Type of sort dropdown

## 9.5. Operations:

-  If user wants to create quiz, click item-1:
   -  System show screen of Create quiz
-  If user wants to sort quiz by increase or decrease date, title a-z, z-a, click item-2
   -  System show item-8, user can select type of sort
-  Users can click item-4 to edit the content and details of a specific quiz they have created.
-  If users decide to remove a quiz they have created, they can click item-5. Confirming the deletion would remove the quiz from their collection.
-  Clicking item-6 allows users to initiate a quiz battle, where they might compete against friends or other users in real-time quiz answering.
-  Users can click item-7 to start a quiz room, where multiple participants can join and answer questions in a collaborative or competitive setting.

---

# 10. Info quizzes

## 10.1. Term:

User logged in

## 10.2. Info quizzes screen

![Info quizzes screen](https://lh3.googleusercontent.com/it2eCkPkpZJCGthAN48MNRc20tNgK4wk47jp9WfDpASnWFxrUA2l1Zgdkom7VIC2ykt861xo3s2F-JIzwCvfqkMhQAdd7I-3UxVgXhdD6M6wt1fMAZTONgNdTUb-uBkEL2xT8CRJdnDH-Z3My2O2zbw)
![Info quizzes screen](https://lh6.googleusercontent.com/d8IZj3Oebid7jrLs2D7UTLgL3_NPMmQeNApEodmReedIhiG-MmgUoSfP4BE1aD-Y9sfTci4Be6jG55Zi87PXRYVu3JGiulw5MX2fuYeWFR1uTvjZhyk4HB-0CiL-E9Qwv8T7ijs5o4E8b5mtm4bscCc=s360)
![Info quizzes screen](https://lh4.googleusercontent.com/ZfHoedIRtcYjy0iUpJFpq6z_DkO2p3CTMLSnLQyU9yzq9MrCWzzpctTRQSpH4Wze6YNX6-RPCoWGS0d-DGc0tjFbnMmiBvMhEuiZXM0UBP5i75R4n9slTp5SoTQKc8w2c48xCS2SaCWuMcPk7qWT5tU=s360)

## 10.3. Summary:

When user create a quiz, they can get quiz info or edit it.

## 10.4. Items description:

-  Item-1: Title Quiz input
-  Item-2: Level ipnut field
-  Item-3: Passing point input
-  Item-4: Total point input
-  Item-5: Category of quiz input
-  Item-6: Decription input
-  Item-7: Thumbnail image filed
-  Item-8: Save button
-  Item-9: Level quiz dropdown
-  Item-10: Category dropdown

## 10.5. Operations:

-  Users can change the value in item-1, item-2, item-3, item-4, item-5, item-6 and item-7:
   -  Item-1 (Title Quiz Input): Users can input or edit the title of the quiz in this field, providing a clear and descriptive name for the quiz they are creating or modifying.
   -  Item-2 (Level Input Field): Users can input or edit the level of the quiz in this field. The level might indicate the difficulty level of the quiz, when clicked, system show item-9
   -  Item-3 (Passing Point Input): Users can input or edit the passing point for the quiz in this field. It represents the minimum score a participant needs to achieve to pass the quiz successfully.
   -  Item-4 (Total Point Input): Users can input or edit the total point value for the quiz in this field. This value might represent the maximum achievable score for the quiz.
   -  Item-5 (Category of Quiz Input): Users can input or edit the category of the quiz in this field. This helps categorize the quiz into relevant topics or themes, when clicked, system show item-10
   -  Item-6 (Description Input): Users can input or edit a description for the quiz in this field. The description might provide additional context, instructions, or information about the quiz.
   -  Item-7 (Thumbnail Image Field): Users can upload or change a thumbnail image for the quiz. This image could visually represent the quiz and make it more engaging for participants.
-  Item-8 (Save Button): Clicking this button saves the changes made to the quiz details, including the title, level, passing point, total point, category, description, and thumbnail image.

---

# 11. Create question

## 11.1. Term:

User logged in

## 11.2. Create question screen

![Create question screen](https://lh3.googleusercontent.com/wlJoEM469eJAJgpnLVKrRsIfTDjzdzrYoH0xZH6kd7YXyINAnAGcItLX9RKkZNvtm7eAQeBoyp64TomunFxD4Fg9GwHKR7Tjqw0v4IDNtvHy_veM_alFrezNT-lU6dV7LDUtVeHesBoyqZLOXhGgu9o)
![Type of question](https://lh3.googleusercontent.com/gamxVax9urG_VN4l8lgfCAM-3uY2NxwqQketIIvDx_vl3xEH23PW7ybVa7wUZyY5JfN-IuLVw07xBrpvPXsz4VM4p-zuGVPxuclxsxp9Njr85V3wWIuKJXHaKQKbteyesXk3TGh8fZ0Az3bz7l5k2KE)
![Time of question](https://lh3.googleusercontent.com/kddxPyTdT884xFRBKVKNWMWM7qYdDgm6ipwnscse1P7T_E7ICEY8WlgIEqKxF7q2ac3s85ZEgzUH4whkq4g9Zof6osX8F0UsqXKPDFWxHUMmzTytrK5NQVzU9UVFp2KURONTJIQRX6WqaVIvr47D1Zw?alr=yes)
![Category of question](https://lh3.googleusercontent.com/ojFofvdXwPVMBYy3Doaz1xuRU4tFBwUEttecFtYJvOF7mGRtBy2XFQKZv_44Ho8wTYqUKSWv_Mk6G8GSa4j-k2ZHJ-rYycbYlqpIDJSkR4WWu-x9MFknUOWh4iTm2rpjX3NiRb6xOzqP0akV6ImU6AQ)

## 11.3. Summary:

User wants to create new questions for Quizzes

## 11.4. Items description:

-  Item-1: Update infor quizzes button
-  Item-2: Change type question button
-  Item-3: Change time question button
-  Item-4: Change category question button
-  Item-5: Exit button
-  Item-6: Save button
-  Item-7: Delete question button
-  Item-8: Edit question button
-  Item-9: Upload image for question
-  Item-10: Input title of question
-  Item-11: Input hint of question
-  Item-12: Input options of question
-  Item-13: Choose true answer for question
-  Item-14: Type of question dropdown
-  Item-15: Time of question dropdown
-  Item-16: Category of question dropdown

## 11.5. Operations:

-  The item-1 enables user to update the information of the existing quizzes.
-  Clicking the item-2 allows users to modify the type of the question, the item-14 will appear.
-  Clicking the item-3 allows users to modify the time of the question, the item-15 will appear.
-  Clicking the item-4 allows users to modify the category of the question, the item-16 will appear.
-  The item-5 allows user to exit the quiz.
-  Clicking the item-6 triggers the saving process, allowing the user to save the changes made to the question.
-  The item-7 permits users to delete the selected question from the quiz.
-  Clicking the item-8 lets users edit the content of the selected question.
-  Using item-9, users can upload an image to be associated with the question, enhancing the visual aspect of the quiz.
-  The item-10 is used to input or edit the title of the question, providing a clear description of what the question entails.
-  Item-11 enables users to input or edit a hint for the question, which can provide additional context or assistance to quiz takers.
-  Item-12 is utilized to input or edit the options for the question, allowing users to customize the answer choices available to quiz takers.
-  Item-13 involves selecting the correct answer among the provided options for the question.
-  The item-14 provides a dropdown menu to select the type of question.
-  The item-15 offers a dropdown menu to set or modify the time allocated for answering the questions.
-  The item-16 presents a dropdown menu to set or change the category of the question.

---

# 12. Waiting ( Participant )

## 12.1. Term:

User logged in

## 12.2. Waiting ( Participant ) screen

![Waiting ( Participant ) screen](https://lh3.googleusercontent.com/6nTl3zESEv0emg5fzNQsJEB72gm-qw_-X6Slo7sekl7zx6gTIKsT8-qOzvDQda5WSueuadEC0VZROuinP2P0DWLfofQTY4s-VLg9Zuj4jKdfBwWghNhXk6VBQlWiWAE7gSIHavV6eK77zcsR9lbEALE)

## 12.3. Summary:

After user joins game of another, system show screen of waiting game, which include other players

## 12.4. Items description:

## 12.5. Operations:

---

# 13. Waiting ( Host user )

## 13.1. Term:

User logged in and host game

## 13.2. Waiting ( Host user ) screen

![Waiting ( Host user ) screen](https://lh5.googleusercontent.com/XBo1tp0iCOEcuAZMIe7_dIzNNytDnEWOOZm0DzEuD7lZMgJZuvKnG-tCZNyNAhmFJveWd1apsgpdn0RSYT8E2cmijEfaxEAa0kezaqTX78govech07l4RWWI8pUXjCV_iYgK44mGlhaDijxpMjOJ2Yk)
![Waiting ( Host user ) screen](https://lh5.googleusercontent.com/Y8O4RieFwsfYWkGn-qKgYwmjlMuvMHHR07SwouKgCAkdUsPOOlmERX_HgOFgcop2oG9sGyhiBG2SzFqz-Vs_I__jskSVU__uJ8gv-dK3Ew-nOgCxhvxgjVycW4vvN4wKkBsjEO1BfgzYNajey6pSROo=s360)
![Waiting ( Host user ) screen](https://lh6.googleusercontent.com/69RWjF82cOKA4n2IdiTi7kIf1NSlWDIpJOOPne52N7i_vxM-CfLIlZmUdctC-fFL7c3O_aV3tcRbXE2f2TgdL1Sac1zBD65A_8sMBOTemvIOIz-EAbrIN_XE2KeUEdD-ePv_wrFrHeUrJcEgRQZaf18=s360)

## 13.3. Summary:

After user host game, system show screen of waiting game, which include other players

## 13.4. Items description:

-  Item-1: Start game button
-  Item-2: Link of game
-  Item-3: QR of game
-  Item-4: Kick user
-  Item-5: End game button

## 13.5. Operations:

-  User wants to start game, click item-1, system show screen of Playing
-  If host wants to kick a user, click Item-4, that user will not allow play game
-  If user wants to end game, click item-5, system will go out to Home page

---

# 14. Playing game (single)

## 14.1. Term:

User logged in

## 14.2. Playing game (single) screen

![ Playing game (single) screen](https://cdn.discordapp.com/attachments/595169001533997066/1138144184717553804/single.png)

## 14.3. Summary:

User joined game of another and play game

## 14.4. Items description:

-  Item-1: Timespan countdown.
-  Item-2: The Quiz
-  Item-3: The settings and information of the quiz
-  Item-4: The Image Field
-  Item-5: The Answer Field

## 14.5. Operations:

-  The item-1 shows the remaining time you have left to complete the quiz.
-  The item-2 displays the current question you need to answer.
-  The item-3 display informs you of the number of questions you've already completed, the number of questions remaining in the current quiz. The Hint and the type of questions
-  The item-4 shows the image of the questions if that question have image
-  The item-5 shows the answer options for the current question.

---

# 15. Playing game (host)

## 15.1. Term:

User logged in

## 15.2. Playing game (host) screen

![Playing game (host) screen](https://cdn.discordapp.com/attachments/595169001533997066/1138147335575187538/Untitled.png)

## 15.3. Summary:

User host game and manage the game

## 15.4. Items description:

-  Item-1: Timespan countdown
-  Item-2: Question data text field
-  Item-3: The settings and information of the quiz
-  Item-4: Answers data field
-  Item-5: Next game button
-  Item-6: View scoreboard button
-  Item-7: Players Answered Information

## 15.5. Operations:

-  The item-1 shows the remaining time you have left to complete the quiz.
-  The item-2 displays the current question you need to answer.
-  The item-3 display informs you of the number of questions you've already completed, the number of questions remaining in the current quiz. The Hint and the type of questions
-  The item-4 shows the answer options for the current question.
-  The item-5 show next question button for host to move to the next question
-  The item-6 show view scoreboard button for host to see the scoreboard of the player
-  The item-7 show players answered information for host to check if how many players is answered.

# 16. End game (participant)

## 16.1. Term:

User logged in and join game of another

## 16.2. End game (participant) screen

![End game( participant ) screen](https://lh4.googleusercontent.com/juijlr3-dxzofnn01RDCN-TF4Lb51WXOgJf5pWI-bmxvRHFgC28onid2BnRg_gKBNkM13M6WIuLKdZ6YQbFSCkE6p23u4YdvP5Y97mxX0-CMUpCSiwJIQv2LSEwMXNMqoOBv1TnJ6Q784iWtDJdrflM)

## 16.3. Summary:

After end game, system will show screen include rank and score of user

## 16.4. Items description:

-  Item-1: Exit game button

## 16.5. Operations:

-  If user wants to exit screen of end game, click item-1, system will go out to Home page

---

# 17. End game (participant)

## 17.1. Term:

User logged in and join game of another

## 17.2. End game (participant) screen

![End game( participant ) screen](https://lh4.googleusercontent.com/juijlr3-dxzofnn01RDCN-TF4Lb51WXOgJf5pWI-bmxvRHFgC28onid2BnRg_gKBNkM13M6WIuLKdZ6YQbFSCkE6p23u4YdvP5Y97mxX0-CMUpCSiwJIQv2LSEwMXNMqoOBv1TnJ6Q784iWtDJdrflM)

## 17.3. Summary:

After end game, system will show screen include rank and score of user

## 17.4. Items description:

-  Item-1: Exit game button

## 17.5. Operations:

-  If user wants to exit screen of end game, click item-1, system will go out to Home page

---

# 18. End game (Play Quizzes user)

## 18.1. Term:

User logged in and play Quizzes

## 18.2. End game (Play Quizzes user)

![End game (Play Quizzes user)](https://lh3.googleusercontent.com/bY80EQpCsdlrS7dVZG3Gt58-B67KvD5DKz65ok2L8e0YeklFfdKkJUcNsNq80uEf8GF_bgyS4O4Fb2gStnLfz-h8qGQYgfeSMHLJpADyHyVtFpucrzKqB-XSFGCcamiyDEkRavyXpTpZn3yC8Z_vWPw)

## 18.3. Summary:

After end game, system will show screen including percentage completed, total number of questions answered correctly and wrongly of user

## 18.4. Items description:

-  Item-1: Exit game button

## 18.5. Operations:

-  If user wants to exit screen of end game, click item-1, system will go out to Home page

---

# 19. End game (Host user)

## 19.1. Term:

User logged in

## 19.2. End game (Host user) screen

![End game (Host user) screen](https://lh6.googleusercontent.com/22E5TfzSorYs3TBAX_DXEOROGyJb_L6axpEQU-D2QUrYCEi-MSYwLx_I9zbKQQc5cWQzUqH4fDvzRHDRy7Y6MzM1zWQuWdSkmKWU1AVv8BFjhhY-2sx1M7SfxBduLXWUIzUWphKZXkkdgLalJBQ1-WE)

## 19.3. Summary:

After end game, system show screen of end game, which include rank and score of all players, and top 3 user

## 19.4. Items description:

-  Item-1: Exit button

## 19.5. Operations:

-  If user wants to exit screen of end game, click item-1, system will go out to Home page

---

# 20. History

## 20.1. Term:

User logged in

## 20.2. History screen

![Library screen 1](https://i.ibb.co/smbhbm2/Screenshot-2023-08-07-095216.png)
![Library screen 2](https://i.ibb.co/PtT87Tr/Screenshot-2023-08-07-095255.png)

## 20.3. Summary:

After logged in, user can view their history, which include all quizzes that user have played

## 20.4. Items description:

-  Item-1: Quiz name

## 20.5. Operations:

-  If user wants to view their detail history, user click Item-1
-  It will show screen of detail history of user (screen 2)

---
