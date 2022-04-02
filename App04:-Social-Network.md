# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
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
### UML: Use Case Diagram (16 marks)
![Use case Diagram](https://raw.githubusercontent.com/22135474/CO453-21S2/main/ConsoleAppProject/App04/Test/use%20case.png)
### UML: Class Diagram (14 marks)
![Class Diagram](https://raw.githubusercontent.com/22135474/CO453-21S2/main/ConsoleAppProject/App04/Test/class.png)
## Testing (18 marks)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/Menu.png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/Post%20message%20(01).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/Post%20photo%20(02).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/comment%20(03).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/remove%20(04).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/like(5).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/find%20by%20user%20(6).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/display%20all%20(7).png)
![](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App04/Test/quit(8).png)
### Black Box Testing

| Test | Expected outcome | pass/fail |
| :----: | :----: | ---- |
| Output menu | Menu works for user | Passed |
| Post message | make a post | Passed |
| Post Image | make an Image post | Passed |
| Add a comment | Comment added to post | Passed |
| Remove post | Post removed from list | Passed |
| Like/dislike post | Like/dislike added/removed | Passed |
| display posts by user | post displayed | Passed |
| display all posts | posts displayed | Passed |
| Quit | application quit | Passed |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Could ask for stuff like age, general location or other for advertising or data reasons   
2. Could have a feature for the privacy of which data can be used and what cant be 
3. Add a feature to stop users from posting the same message for spam reasons
4. Add a way to be able to interact with others through messaging directly  
5. Add a way to beable to share a post to your feed of someone elses 