# Welcome to Documentation page
Here we have the documentation produced by the system analyst for use by the developers to create the system
## Project Documentation 
### System vision
At the end of development our group should have produced a web application capable of presenting general information about the college such as courses and modules available; it will also allow them to register on the website with an email and password at which point they will be allowed to log in and apply to their course of choice. College staff will also be able to log into their own accounts to view what modules they are assigned to. Admin staff will be able to add adverts onto the pages, as well as manually add staff accounts onto the DB for added security as their accounts will have additional permissions.

### Usecase
![Annotation 2022-04-13 210322](https://user-images.githubusercontent.com/98946279/163261188-9402ce10-5fbe-4569-966a-ca19afbd7e99.png)
Use case diagram showing the interactions of the actors with the system. Here it is shown that Student user will be able to view courses available, then view what modules are part of each course. Users can also apply for available courses by registration on the website and then logging in  
Admin staff will be able to manually add courses and the modules belonging to them, they will also be able to add staff members manually as well as add adverts onto the pages.
### Class UML
![MvcProjectUmlDraftV4 ](https://user-images.githubusercontent.com/98946279/163469460-28f8720b-7e91-4524-b04c-a978aa806257.PNG)

UML depicting the classes, methods and attributes within the system. Our system will consist of four main classes and their respective collection classes that will be used to store and potentially display certain parts of the data, such as displaying what staff member is assigned to which module.
The Class course will have stored procedures to view available courses on the website. The student class will also have this function as well as one to add new students to the database once they have registered and applied for a course.

### Navigation 
![MVCprojectUInav](https://user-images.githubusercontent.com/98946279/163460092-c60cbaae-e197-4778-afd0-2580d1816746.png)
The navigation graph is used to show the basic "happy path" users should follow to navigate and interact with the website. all users will start of on the home page as this is the set default starting page for the website.
### ERD
![MvcProjectERDv4](https://user-images.githubusercontent.com/98946279/163469407-09a85695-b068-45a0-aaba-3c8193398b21.PNG)
The ERD shows the relationships between objects and the attributes contained within them. The entity student contains a StudentID which is an integer used to uniquely identify users and is assigned when a student registers on the website; The student entity also contains the student email and Passwords attributes which are stored for student login purposes. The course entity contains the CourseID and Coursename, which will be displayed on the website for the user. The course module entity is contained within course entity as the modules make up the contents of the course.

### Testing
our team ran tests methods through out the development of this application which have ended in success.
![image](https://user-images.githubusercontent.com/98946279/163470589-8b669983-0c0b-4b30-a05b-21fa00cf69ed.png)
![image](https://user-images.githubusercontent.com/98946279/163471072-04fe4c90-6ca4-47fe-ae05-1cc0bfbd3369.png)
![image](https://user-images.githubusercontent.com/98946279/163471179-18b6c14d-097f-4ed9-90b2-838f0992389f.png)


