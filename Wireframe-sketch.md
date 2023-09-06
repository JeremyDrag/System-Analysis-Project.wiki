<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup):
<!-- We'll link to our diagram in the diagrams folder within our repository -->
![Mobile app design](https://github.com/JeremyDrag/System-Analysis-Project/blob/main/diagrams/Mobile_App2.jpg)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
A review of the existing website with feedback from the student body, provided the following 4 essential functions of the homepage.
1. Open the hamburger menu that contains all links for admission, visit, academics, campus life, new and events, and contact us.
2. Open dropdown menu for visit section.
3. Get to campus maps by clicking on link within menu.
4. View campus map
5. Get to parking map by clicking on button for it.
6. View parking map.

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Difficulties with converting website

One of the main issues when converting the website into a mobile-friendly website was making sure that the user was able to get tot all the hot links that they needed. To handle this it can be seen in the wireframe that the menu would be moved to the side of the screen and would slide on and off screen based on the user pressing the box with three lines. This made it so the website was more compact and still easy to use. Another issue was finding a good place to put the Contact Us section. To fix this we also added that to the side menu contained within the box with the three lines.


<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Items removed from the homepage
Here we list any items removed due to space restrictions and why they were ("not an essential function")

<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. Removed apply buttons and instead added one big one that will follow the user throughout the page
   * The amount of apply buttons is overkill for a page that will be used on a phone.
2. Removed some pictures
    * This was in order to keep the page more simplified and less clustered.

No other items were removed from the initial mockup.

***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class -->

# Class Diagram
<!-- put image here -->
![Class diagram](https://github.com/JeremyDrag/System-Analysis-Project/blob/main/diagrams/Class_diagram.png)

<!-- questions -->
## Why it was built the way it is

### Person table
The class diagram that can be seen in the image above is supposed to be the most basic version of the school. To have a school a few things are needed. One of those things is person class. This class is filled with all of the basic data that a person at a school is going to have. In the table, there is an ID because all people on campus have those as identifying numbers. Each person also has a first, middle (would be optional), and last name field for identification. Another thing that each person would have is an email that would be provided by the school. Each person would also have a date of birth for informational and financial reasons. Finally, each person is going to have a race and gender and these two fields would most likely just be used for demographic and statistical reasons.

### Student table
The next table that I want to look at is the student table. This table is connected to the person table because a student is a person. Since it pulls most of its attributes from the person table only a few are needed. One of those fields is a year table to explain what year in school the student is in. Another is the GPA of the student and the last one is the major of the student.

### Grades/Classes table
The next table that I will be talking about is the Grades/Classes table. This table is meant to be connected to the student table beacuse a student has classes and grades. The table itself is going to be full of all of the different classes that the student has taken along with the grades that accompany the class. The first field in this table is the CRN field which is meant to be the main identifier for the class. The next field is the class_code. This is meant to be the code that also goes with the class. For example, the code for this class would be "IS321". After that, there is just the class name for the last identifier so the student has some idea of what the class is about. Finally, there are two attributes that deal with grades, the reason for this is because students' grades get evaluated twice per semester. One of those times is at midterms and the other is at finals. This is why the next two fields are called Midterm_Grade and Final_Grade.

### Professor table
The professor table is another table that is derived from the person table because a professor is a person. Within this table, a couple of extra things were needed. This table has a Salary field that shows how much the professor is paid. It also has the location of the professor's office by using both the Building and Office_Num fields. Finally, in this table, there is a Phone field that would have the phone number of the professor in it.

### Department
The last table that is in the class diagram is the Department table. This table is connected to the professor table because a professor has one too many departments that they belong to. Within this table, there is just some basic information like the name of the department. The building that the department is in. However, the reason why the professor and department tables both have a building is because it is possible that a professor's office may reside in a different building than their department. The last field that is in this table is an Address field that is meant to be a mailing address for that department.
 
## How is building this beneficial for a project
The reason why breaking up a project into objects is good for a project is because it is easier to create parts of a project in steps rather than try to do it all at once. It also gives the project team a better idea of how long the project is actually going to take. The reason however this method of completing a project might not be a good idea is because if the project is very small then it is unnecessary. This is because it might take longer to break the project up into parts rather than just doing the project all at once. For example, if it is just a quick program then it doesn't need to be broken up into parts.