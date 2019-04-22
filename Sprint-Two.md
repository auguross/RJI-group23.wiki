**General Design**

**Function Backlog:** 
>We were unable to greatly modify our functional requirements, as we have yet to speak to Ed McCain.

**ERD:**
![ERD](https://github.com/ElitaNelson/toy-repository/blob/master/group23/ERD.png)

**Design Documents:**
>Data Sources:
>>* RJI Image Bank
>>* User input (pictures uploaded and login info)
>>* Idealo/image-quality-assessment

>Functions:

>* Full Inventory:
>>* **Front End**
>>>* Interface
>>>>* Main screen
>>>>>* Complete toolbar
>>>>>* Complete search javascript and tagging
>>>>>* PHP for finding images
>>>>* Upload page
>>>>>* Upload page
>>>>>* Assessment page
>>>>>>* Current issues: cannot run the server script
>>>>* Login screens
>>>>>* Add all the buttons and fields
>>>* Authentification
>>>>* Add login credentials to POST
>>>* Fetch image files and their data

>>* **Back end**
>>>* Image Assessment script
>>>>* Allow passing of arguments and the return of the score and picture ID
>>>>* Setup ajax so front end can fetch the html to display in >>>>* the view container
>>>>* php page for login
>>>>* php for grabbing images
>>>>* Give correct permissions to make the script runnable
>>>* Database
>>>>* Create on the server
>>>>* Populate
>>>>* Modify ERD if needed

**Visual Design**


**Coding**

**Database Creation Schema**

**Database Creation Schema with (Dummy?) Data**

**First Working Prototype Code**
>*https://github.com/computationalmystic/RJI-group23

**Unit Tests**
>* Upload/assessment
>>* Assessment script is runnable from command line using sample images
>>* Uploading files can be done via the user interface
>>* Image processing can be run from php
>* Main page UI
>>* php/ajax can fetch all images in a directory and display them with the proper data



