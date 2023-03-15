# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
*This shows the activity diagram summarising the program activities*
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Uml%20Design.png)

### UML: Class Diagram 
*This shows my class diagram for the Student Grade app.*<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Class%20Diagram.png)
## Testing

### Console Screen Shot
### Screen Shot 1
Shows Inputting Student marks into student grades app.<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Input%20Marks.png)

### Screen Shot 2
Shows Outputting Student marks into student grades app.<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Output%20Marks.png)

### Screen Shot 3
Shows Outputting Stats(Mean, Min & Max) of student marks into student grades app.<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Output%20Stats.png)

### Screen Shot 4
Shows Outputting Grade Profile of student into student grades app.<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Gradeprofile.png)

### Screen Shot 5
Shows the output of entering invalid choice into student grades app.<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Invalid%20Choice.png)

### Screen Shot 6
Shows the error output of entering special characters(/, *,! etc)into student grades app.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Invalid%20Number.png)



### Results of Unit Testing
*This shows the unit testing passing all the test for App03.*<br>
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/APP03%20Final%20unit%20test.png)
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Extensions, could have created an mobile app version of Student Grades.
2. Improvement, could have added a loop to allow the user to run the student Grades app again.
3. limitations, due to using the given Console.helpers if a user entered a (-)subtracted number it would still carry on with the app, as oppose to other special characters which would give an Invalid output and repeat.
4. Extension could have created a pie chart for the web application.
5. Extension, could have coded for Additional features such as giving the user to input a new students name and outputting it along with the other unique names.