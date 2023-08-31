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
![Mobile app design](https://github.com/JeremyDrag/System-Analysis-Project/blob/main/diagrams/Mobile_App.jpg)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
A review of the existing website with feedback from the student body, provided the following 4 essential functions of the homepage.
1. Apply to the school
2. Schedule a tour with the school
3. get to myMillikin
4. Contact the school

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->

One of the main issues when converting the website into a mobile-friendly website was making sure that the user was able to get tot all the hot links that they needed. To handle this it can be seen in the wiframe that the menu would be moved to the side of the screen and would slide on and off screen based on the user pressing the box with three lines. This made it so the website was more compact and still easy to use. Another issue was finding a good place to put the Contact Us section. To fix this we also added that to the side menu contained within the box with the three lines.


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


<!-- questions -->
## Why it was built the way it is
The class diagram that can be seen in the image above is supposed to be the most basic version of the school. To have a school a few things are needed. One of those things is person class. This class is filled with all of the basic data that a person at a school is going to have. In the table, there is an ID because all people on campus have those as identifying numbers. Each person also has a first, middle (would be optional), and last name field for identification. Another thing that each person would have is an email that would be provided by the school. Each person would also have a date of birth for informational and financial reasons. Finally, each person is going to have a race and gender and these two fields would most likely just be used for demographic and statistical reasons.