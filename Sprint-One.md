Web URL:
http://ec2-18-216-143-126.us-east-2.compute.amazonaws.com/

Functional Requirements
>Web Server:
>>* Host website
>>* Facilitate logging in/out by checking database
>>>Provides a GUI to :
>>>>* upload photos to the image server    
>>>>* Browse images on the image server
>>>>* Download images
>>>The GUI should display:
>>>>* Images
>>>>* Image ratings
>>>>* Dates/times and other metadata
>>>>* Error messages
>>>* Have authorization levels
>>>* Record a log of changes
>>* System to generate new training models

System Requirements:
>* EC2 needs to be able to accommodate a multiple photos being uploaded (figure out max size)
>* Must be able to run the classifier in a reasonable amount of time.


Language Fundamentals : 
> Need examples for Python (we might not need python), because none of us know how to use it
>> (what does “navigate” mean for examples? so basically if we have some example or tutorial and just get keep the stuff you need...not super necessary)
>>> There are plenty of examples and tutorials available
>>>> One example posted in Slack:
>>>> https://www.youtube.com/watch?v=mvlTSMUNQN4&feature=youtu.be

> Need examples for training Idealo.
> Samples exist but we have yet to navigate them.

ER Diagram:
https://drive.google.com/open?id=16_rQEAHOs0vElJT9r-XdRPyGnxJcLIix

Design Documents/Decisions:
>Different components of the software are able to communicate via the server.
>Use Case One: Uploading Files
>>We need a valid login to protect copyrights on images in the database. Compatible file types and sizes are necessary to avoid errors in uploading the files. Error checking also helps with avoiding loss or corruption of files (we have a low tolerance for information loss). Sufficient space on the server to store files is imperative, as there are ton of high quality images and they would ideally all be readily available.

>Use Case Two: Managing Files as User
>>There needs to be a way for managing the files a user owns on the site both for convenience and for functionality. Sorting files based on their rank name or otherwise is a necessary feature for helping users browse and view their pictures. Opening files is an important feature that provides users with means to identify the file other than the file’s name. File deletion is a basic file management function.

>Use Case Three: System Analysis of Pictures
>>Categories or tags are applied to images, because different images will be evaluated under different models (eg: football, soccer, etc). The category is essentially what model the picture was trained under.
This application is a web app because of the ease of update deployment, user and file management, and accessibility. One drawback is each file has to be uploaded by the user and stored on a server in order to be assessed.

>Use Case Four: Logging in and Logging out
>>We need to have a system to protect the intellectual property in the database. The client does not want everyone to have open access to the photos. If a user has an invalid login, they will be able to try again. Logging out serves a similar purpose, ensuring someone who is not the actual account user is unable to manage or view the files if they are not authorized to do so.



 
