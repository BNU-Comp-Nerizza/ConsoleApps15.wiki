# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-UMLDiagram.PNG)
### UML: Class Diagram (16 Marks)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-ClassDiagram.PNG)
## Testing
### Example Screen Shots (36 Marks)
### Features
1. Output and display an application heading

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature1.PNG" width="400" /> 

2. Input a single mark for each of at least 10 students

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature2.PNG" width="400" /> 

3. Display a list of the students together with their mark and their grade

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature3.PNG" width="400" /> 

4. Calculate and display the mean mark, the minimum mark and the maximum mark

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature4.PNG" width="400" /> 

5. Calculate and display a grade profile (the percentage of students obtaining each grade)    

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature5.PNG" width="400" /> 

6. Added new feature to edit the student name

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature6.PNG" width="400" /> 
 
7. A Mobile phone version of the App which can save, open and edit the student and their marks
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature7(WEB).PNG)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature8(WEB).PNG)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-Feature9(WEB).PNG)
### Results of Unit Testing (44 Marks)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-UnitTest.PNG)

## Testing: Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Enter a mark for a student | marks = 100 | 100| 5280 | Pass|
| 02 | Enter a mark for a student | marks = 50| 50 | 10560  | Pass |
| 03 | Enter a mark for a student | marks = 0| 0 | 1.0  | Pass |
| 04 | Enter a invalid mark for a student | mark = -1 | error message | error message | Pass |
| 05 | Enter a invalid mark for a student | mark = 150 | error message | error message | Pass |
| 06 | Enter a invalid mark for a student | mark = 88% | error message | error message | Pass 


![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Images/App03-BlackBox.PNG)
## Evaluation (20 Marks)
1. Add a new feature to edit the name of the student that have been saved (COMPLETED)
2. Add a new feature to enrol student to a course
3. Add a new feature to add a module to a student
4. Add a new feature to remove a student 
5. Add a new feature to search the name of the student to quickly output the grade