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
## Feature Name
Edit Profile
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
## Feature Name: 
Change user password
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


