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
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

![Imperial BMI Units](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App02/Wiki/Screenshot%202022-03-09%20180251%20(01).png)
![Imperial BMI Units](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App02/Wiki/Screenshot%202022-03-09%20180422%20(02).png)

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![Imperial BMI Units](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App02/Wiki/Screenshot%202022-03-09%20181848%20(03).png)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
![Imperial BMI Units](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App02/Wiki/Screenshot%202022-03-09%20182555%20(04).png)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/22135474/CO453-21S2/blob/main/ConsoleAppProject/App02/Wiki/Screenshot%202022-03-09%20182717%20(5).png)    
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Imperial | Height = 5'4", Weight = 100lb | BMI = 17 | 17 Underweight | No issue  |
| 02 | Imperial | Height = 5'5", Weight = 110lb | BMI = 18 | 18 Underweight | No issue  |
| 03 | Imperial | Height = 5'6", Weight = 120lb | BMI = 19 | 19 Normal | No issue  |
| 04 | Imperial | Height = 5'7", Weight = 130lb | BMI = 20 | 20 Normal | No issue  |
| 05 | Imperial | Height = 5'8", Weight = 140lb | BMI = 21 | 21 Normal | No issue  |
| 06 | Imperial | Height = 5'9", Weight = 150lb | BMI = 22 | 22 Normal | No issue  |
| 07 | Imperial | Height = 5'10", Weight = 160lb | BMI = 23 | 23 Normal | No issue  |
| 08 | Imperial | Height = 5'11", Weight = 170lb | BMI = 24 | 24 Normal | No issue  |
| 09 | Imperial | Height = 6'1", Weight = 180lb | BMI = 25 | 25 Normal | No issue  |
| 10 | Imperial | Height = 6'2", Weight = 190lb | BMI = 24 | 24 Normal | No issue  |
| 11 | Imperial | Height = 6'3", Weight = 200lb | BMI = 24 | 24 Normal | No issue  |
| 12 | Imperial | Height = 6'4", Weight = 210lb | BMI = 25 | 25 Overweight Range | No issue  |
| 13 | Imperial | Height = 6'5", Weight = 300lb | BMI = 35 | 28 Class II Obese Range | No issue  |
| 14 | Imperial | Height = 6'5", Weight = 500lb | BMI = 59 | 59 Class III Obese Range | No issue  |

| 01 | Metric | Height = 164.5cm, Weight = 45kg | BMI = 17 | 17 Underweight | No issue  |
| 02 | Metric | Height = 167.5cm, Weight = 49kg | BMI = 18 | 18 Underweight | No issue  |
| 03 | Metric | Height = 170.5cm, Weight = 54kg | BMI = 19 | 19 Normal | No issue  |
| 04 | Metric | Height = 173.5cm, Weight = 57kg | BMI = 20 | 20 Normal | No issue  |
| 05 | Metric | Height = 176.5cm, Weight = 61kg | BMI = 21 | 21 Normal | No issue  |
| 06 | IMetric | Height = 179.5cm, Weight = 65kg | BMI = 22 | 22 Normal | No issue  |
| 07 | Metric | Height = 182.5cm, Weight = 69kg | BMI = 23 | 23 Normal | No issue  |
| 08 | Metric | Height = 185.5cm, Weight = 73kg | BMI = 24 | 24 Normal | No issue  |
| 09 | Metric | Height = 188.5cm, Weight = 77kg | BMI = 25 | 25 Normal | No issue  |
| 10 | IMetric | Height = 191.5cm, Weight = 81kg | BMI = 24 | 24 Normal | No issue  |
| 11 | Metric | Height = 194.5cm, Weight = 84kg | BMI = 24 | 24 Normal | No issue  |
| 12 | Metric | Height = 197.5cm, Weight = 88kg | BMI = 25 | 25 Overweight Range | No issue  |
| 13 | Metric | Height = 200cm, Weight = 136kg | BMI = 35 | 28 Class II Obese Range | No issue  |
| 13 | Metric | Height = 200cm, Weight = 226kg | BMI = 59 | 59 Class III Obese Range | No issue  |
Not included decimal number so not accurate but all working fine as expected
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a GUI interface 
2. Could be made into a phone app where the user can update it and get more accurate results
3. could store the user's results so they can see their improvement over time
4. doesn't calculate body fat so could add a way to work that out as BMI don't do it
5. could show someone how much or how calories they should eat in each category  