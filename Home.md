Features to look for: 

##### 1. Private vs Public courses:

If the course is private, the private text will be displayed on the bottom  right corner of the course card image  in the home screen
![Test](https://preview.ibb.co/k6gqBK/private_course_example.png)

It can be toggled between private and public at https://react-course-manager.herokuapp.com/



***

#### Important note : 

Creating new course, is not in the scope of the requirement.  
So please evaluvate based on the existing courses 

Click the pencil icon in the  the course card to edit.
https://react-course-manager.herokuapp.com/




Why?
A new course can be added  at 
https://react-course-manager.herokuapp.com/
But if the content will not be available until you add the course to this mean implemntation database. 

Each new course added, must be added to the Mongo DB


 - The functionality of admin screen has been put in the section screen itself. Login as admin, you will see the

 - Auto logout on idle timeout has been implemented with ng-idle. As of now, the timer is set for 30 minutes. It is configurable in the const file.


## What could've been better 

Performance : 

As of now for each url, the profile is being fetced from the  server to avoid  sending results to the parent components and implement a role based navbar. 

To avoid that, ngRx(redux) can be used. But implementation of that requires some work which is way out of the scope of the project






