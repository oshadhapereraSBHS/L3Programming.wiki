# Testing

Testing was done when each task were completed in [GitHub planning board](https://github.com/users/oshadhapereraSBHS/projects/2/). Additional testing was done with an end user in three stages, where the user was allowed to navigate through the website - feedback and any errors identified were used to improve the website. Screen recordings and explanations of these are detailed below.

### Testing stage 1

**Screen recording of testing**
[Video 1](https://sbhsschool-my.sharepoint.com/:v:/g/personal/oshadha_perera_sbhsstudent_school_nz/EcyBI9Xr3YtHm4AA9bojTP8BI-2Qj4YuxWxcUm3fHfLurA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=mNrjc5)

**Issues identified and changes made**
This is at an intial stage of testing. At the moment, only the catalogue page is developed, and overlays can be viewed when pressed on listed images. Further areas of development include adding a gallery, home page and contact form, in addition to the catalogue. I will also look to add options to filter search results.

### Testing stage 2

**Screen recording of testing**
[Video 2](https://sbhsschool-my.sharepoint.com/:v:/g/personal/oshadha_perera_sbhsstudent_school_nz/EQB6y36u9tlNn19P6vOeBhcBTwSOOZIJNhtBv5IkVGC0og?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=pFr9SM)

**Issues identified and changes made**
- Feedback from users mentioned that using one font choice was not very appealing. Therefore, two contrasting fonts, 'Tiemann' and 'Montserrat', were used. These two fonts create contrast (due to one being serif and the other being sans-serif) and therefore improve the visual appeal of the website. Montserrat gives a modern feeling and Tiemann gives a older feeling which is what I also want to covery through the website (Even though the items in the museum might be old, it is being modernised to present digital collections through UI platforms).
- In contact page, form has required fields, but the form wasn't checking for this when being submitted. Therefore, if conditions were address to checked whether each of first name and email were filled in before when being submitted. If not, alerts were displayed asking for this information.
- In gallery, the slideshow allows looping through the images array when left or right buttons were clicked. However, this stops at each end of the array (boundaries) - e.g. pressing left arrow at the first image doesn't do anything. To resolve this, if conditions were added so that the the loop goes back tot he opposite end of the array at boundaries.
- The first time a user goes to the catalogue page, the heading for filters is shown even though no results are displayed. This was removed so that only the search bar is shown.
- Users can only filter results once. Once the results are narrowed down one time, they can't be further filtered. This was modified so that the filtered results can be further filtered again and again.

### Testing stage 3

**Screen recording of testing**
[Video 3](https://sbhsschool-my.sharepoint.com/:v:/g/personal/oshadha_perera_sbhsstudent_school_nz/EZiXWM68kcFMsgzOd9JR4TAB86Mc3f3czFQXu5MQf1xbLg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=Lrdzz5)

**Issues identified and changes made**
- Images shown in gallery slideshow were of different sizes (height and width) so its wasn't very user friendly when going through the slideshow. For example, to press the close icon, user has to scroll up. To fix this, view height was used to give a set height for each image.
- In contact page, form wasn't checking whether a message was being entered. If condition was modified so that the form only shows thank you message when message is entered.
- In catalogue, if a search result didn't match the items, then an empty page is returned. This was modified to show a message that says search didn't retireve any results.
- When all filters are unchecked and apply is pressed (boundary case), an empty page is returned. Ideally, this should remove every filter and show all relevant results for the previously entered search term. Code was modified to do this.


### Testing stage 4

**Screen recording of testing**
[Video 4](https://sbhsschool-my.sharepoint.com/:v:/g/personal/oshadha_perera_sbhsstudent_school_nz/EV3xE4T43x9KmbxObTlUSaABUmVcHEIoLQcP3GqvPlsobw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=tzVox2)

**Changes made**
- In contact page, form wasn't checking whether valid email was being entered. Code was modified to only show thank you message when valid email was entered (Valid email was defined as one with at least 1 alphanumeric character, then @, then at least 1 alphanumeric character, then dot and then at least 2 alphanumeric characters). Valid phone number will not be checked because phone number is not a required field.
- Predictive text was added to search bar that will check entered letters against item names. Predictive text will be displayed as long as the search term being entered matches a item name's letters consecutively.


**Screen recording of predictive text and email validation**
[Video 5](https://sbhsschool-my.sharepoint.com/:v:/g/personal/oshadha_perera_sbhsstudent_school_nz/EVgYZ-1z6V5KlYW-DnUfFRUBH3Uw7CkJyzbaY6SZLCkNEA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=dtrSx2)

# Relevant Implications

### Functionality

### Aesthetics

### Future proofing

### Areas for future development