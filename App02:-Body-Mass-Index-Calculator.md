# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/App02-UMLdiagram.PNG)
## Testing
### Console Screen Shots (12 Marks)
Imperial Normal

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Imperial-Normal(Console).PNG" width="400" /> 

Metric Underweight

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Metric-Underweight(Console).PNG" width="400" /> 

Imperial Overweight

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Imperial-Overweight(Console).PNG" width="400" /> 

Metric Obese Class I

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Metric-Obese1(Console).PNG" width="400" /> 

Imperial Obese Class II

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Imperial-Obese2Console).PNG" width="400" /> 

Metric Obese Class III

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Metric-Obese3(Console).PNG" width="400" /> 

Console Validation

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/Validation(Console).PNG" width="400" /> 

### Web Screen Shots (12 Marks)
Web Homepage 

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Homepage.PNG" width="400" />    


Imperial Calculation


<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Imperial(Normal).PNG" width=400 /> 


Imperial Result

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Imperial(Normal)-Result.PNG" width=400/>


Metric Calculation

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Metric(Underweight).PNG" width=400 />

Metric Result     

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Metric(Underweight)-Result.PNG" width=400 />

Console Validation

<img src="https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/WebApp-Validation.png" width="400" /> 
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
![Activity Diagram](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Images/App02-UnitTest.png)
## Evaluation (20 Marks)
1. Multiple calculation. The calculation would continue until the user choose exit option
2. Improve the web interface by putting the result on the same page
3. Add more input for the user including age or gender for more accurate calculation
4. Add an exit option on the console menu
5. Added suggestion on how to lose weight or gain weight for the underweight and overweight