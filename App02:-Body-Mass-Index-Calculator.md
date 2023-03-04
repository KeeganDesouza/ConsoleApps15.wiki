# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*This shows the activity diagram summarising the program activities*
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20UML%20diagram.png)
### UML Class Diagram (10 Marks)
*Unable to create class diagram for app01 due to issues with visual studio 2022.*
## Testing
### Console Screen Shots
*This are example screen shot(s) showing the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups 
 
### Screen Shot 1
Shows Working application with metric units.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Working.png) 

### Screen Shot 2
Shows the result of entering an invalid metric numbers.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Invalid%20metric%20Number.png) 
 
### Screen Shot 3
Shows Working application with imperial units.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Console%20ss.png)    

### Screen Shot 4
Shows the result of entering an invalid imperial numbers.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Invalid%20imperial%20number.png)

### Screen Shot 5
Shows the result of entering an invalid choice.
![BMI Calculator](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Invalid%20Choice.png)
            
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box tests for Metric Unit (height:Cm, Weight:Kg)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 162.5, weight = 45.5 | BMI = 17 | 17  | OK |
| 02 | Underweight max | height = 162.5, weight = 47.1 | BMI = 18 | 18 | OK |
| 03 | Healthy min | height = 154.9, weight = 45.5  | BMI = 18 | 18  | OK |
| 04 | Healthy max | height = 154.9, weight = 59.1 | BMI = 24 | 24 | OK |
| 05 | Overweight min | height = 157.4, weight = 63.6  | BMI = 25  | 25  | OK |
| 06 | Overweight max | height = 157.4, weight = 72.7 | BMI = 29  | 29 | OK |
| 05 | Obese1 min | height = 152.4, weight = 70.5  | BMI = 30  | 30  | OK |
| 06 | Obese1 max | height = 152.4, weight = 79.5 | BMI = 34  | 34 | OK |
| 09 | Obese2 min | height = 154.9, weight = 84.1 | BMI = 35 | 35  | OK |
| 10 | Obese2 max | height = 154.9, weight = 95.5 | BMI = 39  | 39 | OK |
| 11 | Obese3 min | height = 152.4, weight = 93.2 | BMI = 40 | 40 | OK |
| 12 | Obese3 max | height = 152.4, weight = 97.7 | BMI = 42 | 42 | OK |

### Black Box tests for Imperial Unit (height:feet;inches, Weight:stones;pounds)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 5'4", weight = 7 stone and 2.31 lb | BMI = 17 | 17  | OK |
| 02 | Underweight max | height = 5'4", weight = 7 stone and 5.84 lb | BMI = 18 | 18 | OK |
| 03 | Healthy min | height = 5'1", weight = 7 stone and 2.31 lb  | BMI = 18 | 18  | OK |
| 04 | Healthy max | height = 5'1", weight = 9 stone and 4.29 lb | BMI = 24 | 24 | OK |
| 05 | Overweight min | height = 5'2", weight = 10 stone and 0.21 lb  | BMI = 25  | 25  | OK |
| 06 | Overweight max | height = 5'2", weight = 11 stone and 6.28 lb | BMI = 29  | 29 | OK |
| 05 | Obese1 min | height = 5'0", weight = 11 stone and 1.43 lb  | BMI = 30  | 30  | OK |
| 06 | Obese1 max | height = 5'0", weight = 12 stone and 7.27 lb | BMI = 34  | 34 | OK |
| 09 | Obese2 min | height = 5'1", weight = 13 stone and 3.41 lb | BMI = 35 | 35  | OK |
| 10 | Obese2 max | height = 5'1", weight = 15 stone and 0.54 lb | BMI = 39  | 39 | OK |
| 11 | Obese3 min | height = 5'0", weight = 14 stone and 9.47 lb | BMI = 40 | 40 | OK |
| 12 | Obese3 max | height = 5'0", weight = 15 stone and 5.39 lb | BMI = 42 | 42 | OK |


*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvements, could have created an mobile app version of this BMI.
2. Improvement, could have added a loop to allow the user to run the BMI again.
3. limitations, due to using dericks console.helpers if a user entered a -5 it would still carry on with the app as oppose to other special characters which would give an Invalid output and repeat.
4. Extension could have created my own console.helpers to make the app more robust.
5. Improvement, could have refactored my code to make it even easier to understand.