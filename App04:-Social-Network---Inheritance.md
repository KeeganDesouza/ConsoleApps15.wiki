# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20UML%20Diagram.png)
### UML: Class Diagram
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Class%20Diagram.png)
## Testing
### Screenshot #1: Post Message
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Post%20Image.png)
### Screenshot #2: Post Image
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Post%20Image.png)
### Screenshot #3: Remove Post
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Remove%20Post.png)
### Screenshot #4: Display All Post
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Display%20all%20Posts.png)
### Screenshot #5: Display By Author
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Display%20by%20author.png)
### Screenshot #6: Add Comment
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Add%20Comment.png)
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Add%20Comment%202.png)
### Screenshot #7: Like Posts
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Like%20Posts.png)
### Screenshot #8: Unlike Posts
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Unlike%20Posts.png)
### Screenshot #9: Quit
![Class Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Quit.png)

### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 1 |Remove Post  | Entered "0" in remove post ID prompt |Error Number must be between 1 and ListLENGHT|Number must be between 1 and 5| Works
| 2 |Main Menu |Entered "10" for choice  |Prompt: Number must be between 1 and 9|Number must be between 1 and 9|Works
| 3 |Like Posts |Entered "-" in post ID Like prompt|Invalid Number|INVALID NUMBER!|Works
| 4 |Dislike Posts |Entered "-0" in post ID Like prompt  |Number must be between 1 and ListLENGHT|Number must be between 1 and 2|Works
| 5 |Add Comment |Entered "A" in post ID comment|Invalid Number|INVALID NUMBER!|Works

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation cannot add real digital image files such as (JPEGs,png etc).
2. Improvement Should have created web application Interface for this application.
3. Extension could have added further feature such as Display by date for easier search of posts.
4. Improvements I could have refactored the code even more especially the like and dislike buttons I could have put them together and used if statements to allow the user to choose whether they want to like or dislike the post rather than creating two private method. 
5. Extension could have added a code to help Save posts in a database however due to the lack of knowledge I wasn't able to do so.
