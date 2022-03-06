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

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(8).png)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*
![Activity Diagram](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(6).png)

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://raw.githubusercontent.com/22135474/CO453-21S2/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(01).png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![Screen Shot](https://raw.githubusercontent.com/22135474/CO453-21S2/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(02).png)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screen Shot](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(3).png)
### Screen Shot 4
Screen shots showing that the outstanding features are working

![Screen Shot](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(4).png)
## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Screen Shot](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App01/Wiki/Screenshot%202022-02-28%20(5).png)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | Miles = 1 | Feet = 5280 | 5280 | Passed |
| 02 | Feet to Miles | Feet = 5280 | Miles = 1 | 1 | Passed |
| 03 | Kelometer to Feet | Kelometer = 1 | Feet = 3280.8398950131 | 3280.8398950131 | Passed |
| 04 | Metres to Miles | metres = 3218.688 | Miles = 2 | 2 | Passed |
| 05 | Millimeters to feet | Millimeter = 1000 | Feet = 3.2808398950131 | 3.2808398950131 | Passed |
| 06 | Inch to meters | Inch = 100 | Meters = 2.54 | 2.54 | Passed |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Passed | "Please enter valid input." |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Passed | "Can not input negitive number." |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Passed | "Please enter valid input." |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Could have a mobile app for mobile devices 
2. Could have a GUI for better user experience 
3. Could a feature to implement new conversions easier  
4. After an error has occurred it could show the error and reset the user to still be able to use it rather than ending the session 
5. An extension could be being built into a website for users to be able to have easy access to it when they need 
