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



## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data

![2023-03-10_14-52-45](https://user-images.githubusercontent.com/112574060/224356561-7da921b5-5e78-4f59-a0eb-46e6dc10449b.png)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![screenshot4](https://user-images.githubusercontent.com/112574060/224358667-e6fa6623-45ba-4e2b-b616-375c9c07e2d5.png)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

![screenshot2](https://user-images.githubusercontent.com/112574060/224356134-c1439343-891f-4539-8cd7-7d116217143d.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560  | yes |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | yes |
| 03 | Miles to Metres | metres = 2.0 | 3218.68 | 3218.68 | yes |
| 04 | Metres to Miles | metres = 3218.68 | 2.0 | 2.0 | yes |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | yes |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0  | yes |

![blackbox1](https://user-images.githubusercontent.com/112574060/224363257-4ca7bf0a-e149-46a3-a8ea-dc4688b8cc95.png)

![blackbox2](https://user-images.githubusercontent.com/112574060/224363301-4c8ce000-a885-4376-a42a-366a392994f8.png)

![blackbox3](https://user-images.githubusercontent.com/112574060/224363338-4eede2b4-30b1-4987-9b55-d5fabb75e2c9.png)

![blackbox4](https://user-images.githubusercontent.com/112574060/224363360-bef20420-281f-4bfd-8735-5ff697d1c429.png)

![blackbox5](https://user-images.githubusercontent.com/112574060/224363414-3d6cc32a-993e-4956-b2f9-4fb295972a80.png)

![blackbox6](https://user-images.githubusercontent.com/112574060/224363458-4f6b0824-086a-4c25-9ae0-d395babccaef.png)

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation