# Welcome to the Autofill-Buddy wiki!

**Motivation-**
* As a student who is looking for a job/internship how many applications have you sent out? We're 100% sure that most of your answers would be close to 400-500 applications!
* We are doing the same, constantly sending out applications daily and it is cumbersome to copy and paste data from your resume.
* The Automatic Resume Parser fails to read some sections or it merges 2 sections of your internship and your projects and you have to edit it constantly.
* We've faced the same issue hence we decided to build Auto-Fill buddy.

**How does this work!?-**
* The initial release for this project allows you to store data in variables and then you could simply just click the extension and choose the variable name to fill out the field.
* For example, you've worked at XYZ technologies, and you have more information to share than your resume conveys, you could simply store that information in a variable called "Work Experience 1" and when you're applying choose the text box and this variable from the plugin and voila, all that information is in that field.
* Combined with using Google autocomplete for the address, phone number and name fields and this plugin, you will be able to save a drastic amount of time in applications!

**Functionalities**
* Profiles: The profiles section allows users to store multiple resumes divided as profiles. The `View Profile` and `New Profile` page are handled by `viewProfile.js` and `newProfile.js` respectively. Inline use of javascript is avoided as the chrome extension doesn't allow it for security reasons.

    [1] viewProfile.js: It loads the data stored in chrome.storage corresponding to the clicked profile and manipulates DOM using ids.
    
    [2] newProfile.js: This file handles new profile creation and allows manipulations to the number of work experiences and educations as required. Functions of this file assign ids to workex and education as they are added or removed. "chrome.storage" is used to store the newly created profile with the profileName as the identification(key) to retrieve the data entry from chrome storage.


-----TO-DO-----
1. Example/Video of working
2. Future Scope 
