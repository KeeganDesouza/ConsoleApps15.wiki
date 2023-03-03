# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*This is my own activity or use case diagram representing how my app is supposed to work.*
![Activity Diagram](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20chart.png)
### Class Diagram
*Unable to create class diagram for app01 due to issues with visual studio 2022.*

## Required Screen Shots
### Screen Shot 1
Screen shots shows that the conversions are valid and working.
![Screen Shot](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Working%20.png)
### Screen Shot 2 
Entering an invalid distance. 
This shows a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![image](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Invalid%20Distance.png)
### Screen Shot 3
Screen shots shows invalid choice of distance unit.<br>
![Screen Shot](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Invalid%20output%201.png)
### Screen Shot 4
Screen shots showing that the outstanding features are working.
![Screen Shot](https://github.com/KeeganDesouza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Outstanding%20feature.png)
## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box for Feet
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Feet to Meters | Feet = 2.0 |0.6096  |0.6096  |Ok |
| 02 | Feet to Miles | Feet = 2.0 |0.000378788  |0.000378788  |Ok |
| 03 | Feet to Kilometers | Feet = 2.0 |0.0006096  |0.0006096  |Ok |
| 04 | Feet to Centimeters | Feet = 2.0 |60.96  |60.96  |Ok |
| 05 | Feet to Milimeters |Feet  = 2.0 |609.6  |609.6  |Ok |
| 06 | Meters to Feet | Meters = 0.6096  | 2.0 |2.0  |Ok |
| 07 | Miles to Feet | Miles = 0.000378788  | 2.0 |2.0  |Ok |
| 08 | Kilometers to Feet | Kilometers = 0.0006096  | 2.0 |2.0  |Ok |
| 09 | Centimeters to Feet | Centimeters = 60.96  | 2.0 |2.0  |Ok |
| 10 | Milimeters to Feet | Milimeters = 609.6  | 2.0 |2.0  |Ok |

### Valid Black Box for Meters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Meters to Feet | Meters = 2.0 |6.56168  |6.56168  |Ok |
| 02 | Meters to Miles | Meters = 2.0 |0.00124274  |0.00124274  |Ok |
| 03 | Meters to Kilometers | Meters = 2.0 |0.002  |0.002  |Ok |
| 04 | Meters to Centimeters | Meters = 2.0 |200  |200  |Ok |
| 05 | Meters to Milimeters | Meters  = 2.0 |2000  |2000  |Ok |
| 06 | Feet to Meters | Meters = 6.56168   | 2.0 |2.0  |Ok |
| 07 | Miles to Meters | Miles = 0.00124274  | 2.0 |2.0  |Ok |
| 08 | Kilometers to Meters | Kilometers = 0.002  | 2.0 |2.0  |Ok |
| 09 | Centimeters to Meters | Centimeters = 200   | 2.0 |2.0  |Ok |
| 10 | Milimeters to Meters | Milimeters = 2000  | 2.0 |2.0  |Ok |

### Valid Black Box for Miles
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | Miles = 2.0 |10560  |10560  |Ok |
| 02 | Miles to Meters | Miles = 2.0 |3218.70  |3218.69  |Ok |
| 03 | Miles to Kilometers | Miles = 2.0 |3.21870  |3.21870  |Ok |
| 04 | Miles to Centimeters | Miles = 2.0 |321870  |321870  |Ok |
| 05 | Miles to Milimeters | Miles  = 2.0 |3218700  |3218700  |Ok |
| 06 | Feet to Miles | Feet = 10560  | 2.0 |2.0  |Ok |
| 07 | Meters to Miles | Meters = 3218.70   | 2.0 |2.0  |Ok |
| 08 | Kilometers to Miles | Kilometers = 3.21870  | 2.0 |2.0  |Ok |
| 09 | Centimeters to Miles | Centimeters = 321870    | 2.0 |2.0  |Ok |
| 10 | Milimeters to Miles | Milimeters = 3218700  | 2.0 |2.0  |Ok |

### Valid Black Box for Kilometers
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Kilometers to Feet | Kilometers = 2.0 | 6561.68 |6561.68  |Ok |
| 02 | Kilometers to Meters | Kilometers = 2.0 | 2000 |2000  |Ok |
| 03 | Kilometers to Miles | Kilometers = 2.0 | 1.2427377513 |1.2427377513  |Ok |
| 04 | Kilometers to Centimeters | Kilometers = 2.0 | 200000 |200000  |Ok |
| 05 | Kilometers to Milimeters | Kilometers = 2.0 | 2000000 |2000000  |Ok |
| 06 | Feet to Kilometers | feet = 6561.68 | 2.0 |2.0  |Ok |
| 07 | Metres to Kilometers | Metres = 2000 | 2.0 |2.0  |Ok |
| 08 | Miles to Kilometers | Miles = 1.2427377513 | 2.0 |2.0  |Ok |
| 09 | Centimeters to Kilometers | Centimeters = 200000 | 2.0 |2.0  |Ok |
| 10 | Milimeters to Kilometers | Milimeters = 2000000 | 2.0 |2.0  |Ok |

### Valid Black Box for Centimeters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Centimeters to Feet | Centimeters = 2.0 |0.0656167979  |0.0656167979  |Ok |
| 02 | Centimeters to Meters | Centimeters = 2.0 |0.02  |0.02  |Ok |
| 03 | Centimeters to Miles | Centimeters = 2.0 |1.2427e-5  |1.2427e-5  |OK |
| 04 | Centimeters to Kilometers | Centimeters = 2.0 |2e-05  |2e-05  |Ok |
| 05 | Centimeters to Milimeters | Centimeters = 2.0 |20  |20  |Ok |
| 06 | Feet to Centimeters | feet = 0.0656167979  | 2.0 |2.0  |Ok |
| 07 | Metres to Centimeters | Metres = 0.02   | 2.0 |2.0  |Ok |
| 08 | Miles to Centimeters | Miles = 1.2427e-5  | 2.0 |2.0  |Ok |
| 09 | Kilometers to Centimeters | Kilometers = 2e-05  | 2.0 |2.0  |Ok |
| 10 | Milimeters to Centimeters | Milimeters = 20 | 2.0 |2.0  |Ok |

### Valid Black Box for Milimeters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Milimeters to Feet | Milimeters = 2.0 |0.0065616798  |0.0065616798  |Ok |
| 02 | Milimeters to Meters | Milimeters = 2.0 |0.002  |0.002  |Ok |
| 03 | Milimeters to Miles | Milimeters = 2.0 |1.2427e-6  |1.2427e-6  |Ok |
| 04 | Milimeters to Kilometers | Milimeters = 2.0 |2e-06  |2e-06   |Ok |
| 05 | Milimeters to Centimeters |Milimeters  = 2.0 |0.2  |0.2  |Ok |
| 06 | Feet to Milimeters | feet = 0.0065616798  | 2.0 |2.0  |Ok |
| 07 | Meters to Milimeters | Meters = 0.002 | 2.0 |2.0  |Ok |
| 08 | Miles to Milimeters | Miles = 1.2427e-6    | 2.0 |2.0  |Ok |
| 09 | Kilometers to Milimeters | Kilometers = 2e-06  | 2.0 |2.0  |Ok |
| 10 | Centimeters to Milimeters | Centimeters = 0.2 | 2.0 |2.0  |Ok |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message & repeat  | Ok |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | mile -264000  |Used the consolehelpers to check for validation it does not work with - numbers however special character input do get an error message & repeat. |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message & repeat |Ok|

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvements, could have created an mobile app version of this Distance Converter.
2. Improvement, could have added a loop to allow the user to run the Distance Converter again.
3. limitations, due to using dericks console.helpers if a user entered a -5 it would still carry on with the app as oppose to other special characters which would give an Invalid output and repeat.
4. Extension could have created my own console.helpers to make the app more robust.
5. Improvement, could have refactored my code to make it even easier to understand.