# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/App01-UnitCon-ClassDiagram.png)
## Testing: Screen Shots (16 Marks)
_Miles to Feet_

![Miles to Feet](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Miles%20to%20Feet%20Sample.png)

_Feet to Miles_

![Miles to Feet](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Feet%20to%20Miles%20Sample.png)

_Miles to Meters_

![Miles to Meters](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Miles%20to%20Meters%20Sample.png)

_Meters to Miles_

![Meters to Miles](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Meters%20to%20Miles%20Sample.png)

_Feet to Meters_

![Feet to Meters](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Feet%20to%20Meters%20Sample.png)

_Meters to Feet_

![Meters to Feet](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/Meters%20to%20Feet%20Sample.png)

Web Application App 01
![WebApp](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/WebApp-01-Sample.png)


## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Images/App01-UnitTest.png)
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | Pass|
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560  | Pass |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0  | Pass |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0  | Pass |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34  | Pass |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69  | Pass |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0  | Pass |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0  | Pass |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084  | Pass |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168  | Pass |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0  | Pass |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0  | Pass |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | Error Message from VS | System.FormatException: 'Input string was not in a correct format.' |
| 02 | Invalid unit | choice = 55 | Error Message | Error Message | Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |
| 03 | Invalid number | choice = "miles" | Error Message | Error Message  | Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit  |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add more units to convert as the conversion is limited to three units only
2. Need validation input to stop the program when there is an error
3. Add an exit option on the menu.
4. Multiple conversion. The conversion would continue until the user choose exit option 
5. Improve the interface of the calculator