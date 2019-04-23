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

**Visual Design:**
![Design](https://i.imgur.com/l8AkDhF.png)
[Example](http://ec2-3-19-26-147.us-east-2.compute.amazonaws.com/)


**Demo - First working prototype:**
>[http://ec2-3-19-26-147.us-east-2.compute.amazonaws.com/upload.html](http://ec2-3-19-26-147.us-east-2.compute.amazonaws.com/upload.html)


**First Working Prototype Code**
>https://github.com/computationalmystic/RJI-group23/tree/master/First%20working%20prototype

**Database Creation Schema**
>https://github.com/computationalmystic/RJI-group23/blob/master/rjidb.sql

**Database Creation Schema with (Dummy?) Data**
>https://github.com/computationalmystic/RJI-group23/blob/master/rjidb%20(with%20bogus).sql


**Unit Tests**
>* Upload/assessment
>>* Assessment script is runnable from command line using sample images
>>* Uploading files can be done via the user interface
>>* Image processing can be run from php
>* Main page UI
>>* php/ajax can fetch all images in a directory and display them with the proper data

**Status Update**
>Completed Items:
>* Partial UI completion
>* Picture upload 
>* Script that runs the image assessment
>* Image assessment is possible from command line
>* Database files are written
>* Database is created on the server and populated with some dummy data
>* PHP is able to run the assessment on a batch of files



