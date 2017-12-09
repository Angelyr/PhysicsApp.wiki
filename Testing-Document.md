Main Screen:
Click Search Button:
Search Class opens and then runs.
Click Equations Button:
List of all equations is displayed
Click Variables Button:
List of all variables is displayed
Click Constants Button:
List of all constants and their values is displayed
Click Unit Convert Button:
Unit Convert class opens and then runs.
Click Problem Search Button:
Problem Search class opens and then runs.
Click Favorites Button:
Favorites class opens and then runs.
Click Recently Used Button:
List of recently used equations is displayed.
Click Derivative Calculator Button:
Derivative Calculator class opens and then runs
Click Options button
Imperial and Metric are displayed
Click Imperial button
Units in constants list are changed to Imperial units
Click Metric button
Units in constants list are changed to metric units
      13. Metric Setting 
User click on “Imperial”, all the constant units are switched to imperial system
User click on “Metric”, all the constant units are switched to international metric system. 

Search Bar:
Click variable or constant
Search class opens and then runs
Variable or constant is in the search bar
Click equal sign
Equation class opens and runs
Equation is in text box
Enter variable or constant
List of all equations with variable or constant is displayed
Enter multiple variables or constants separated by commas
List of equations containing all the variables and constants is displayed
Enter full variable name
List of equations containing the variable is displayed
Enter multiple full variable names
List of equations containing all of the variable names are displayed
Enter a term that is not a variable or constant
Empty list is displayed

Equations List:
Click variable or constant
Search class opens and then runs
Variable or constant is in the search bar
Click equal sign
Equation class opens and runs
Equation is in text box

Variables List:
Click variable
Search class opens and then runs
Variable is in the search bar

Constants List:
Click constants
Search class opens and then runs
Constant is in the search bar

Problem Search:
Enter nothing
Search class opens and then runs
Search bar is empty
Enter terms that are not variables or constants
Search class opens and then runs
Search bar is empty
Enter a variable or a constant
Search class opens and then runs
Search bar contains variable or constant
Enter multiple variables or constants
Search class opens and then runs
Search bar contains all variables and constants separated by commas
Enter multiple terms, some which are variables and constants, some which aren’t
Search class opens and then runs
Search bar contains only the variables and constants separated by commas

Recently Used:
If not equations have been used
Displays empty list 
After equation is clicked
Displays equation clicked
After multiple equations have been clicked
Displays all equations that have been clicked
Equations sorted from time clicked
After same equation has been clicked 2 or more times
List displays equation once
Clicking on equation again does not change list
After more than 10 equations have been clicked’
List only displays the last 10 equations that have been clicked
Older equations are not displayed
Click variable or constant
Search class opens and then runs
Variable or constant is in the search bar
Click equal sign
Equation class opens and runs
Equation is in text box

Equation Class:
Solve button is clicked
The Calculator class open and runs
The equation is displayed at the top
Convert Units button is clicked
Unit Converter class opens and runs
The equation is displayed at the top
Add To Favorite button is clicked
Added To Favorite text is displayed
Favorite class opens and then runs
Equations will now appear in favorites list
Add To Favorite button is clicked more than once
Equation Already Added is displayed
Favorites list remains the same
Similar Equations button is clicked
List class opens and runs
Equation is displayed at the top
List of equations with the same variables or constants is displayed

Calculator Test Cases:
Test corner cases:
Both input numbers are empty and click on any button. The inputs are regarded as zero.
One of the input numbers is empty and click on any button. The empty number is regarded as zero.
Zero to the power zero result one.
Any number divide zero display infinity.
Log 0 displays negative infinity
Log base 0 (0) displays NaN
Any number Mod zero displays NaN
      2. Test add button:
Input 1 for first number, input 2 for second number. Click on the add button. The result textview should display 3.
Input 2.1 for first number, input 2.3 for second number. Click on the add button. The result textview should display 4.4.
3. Test minus button:
Input 1 for first number, input 2 for second number. Click on the minus button. The result textview should display -1.
Input 2.1 for first number, input 2.3 for second number. Click on the minus button. The result textview should display -0.2.
4. Test multiplication button:
Input 2 for first number, input 2 for second number. Click on the multiply button. The result textview should display 4.
Input 2.1 for first number, input 2.3 for second number. Click on the multiply button. The result textview should display 4.83.
5. Test division button:
 Input 2 for first number, input 2 for second number. Click on the divide button. The result textview should display 1.
Input 2.1 for first number, input 2.3 for second number. Click on the divide button. The result textview should display 0.91....
6. Test power button:
 Input 2 for first number, input 2 for second number. Click on the power button. The result textview should display 4.
Input 2.1 for first number, input 2.3 for second number. Click on the power button. The result textview should display 5.5
7. Test log button:
 Input 2 for first number, input 2 for second number. Click on the log button. The result textview should display 1.
Input 2.1 for first number, input 2.3 for second number. Click on the log button. The result textview should display 1.12..
8. Test ln button:
 Input 2 for first number, input 3 for second number. Click on the ln button. The result textview should “1st:0.69 2nd:1.10”
Input 2.1 for first number, input 2.3 for second number. Click on the ln button. The result textview should display“1st:0.74 2nd:0.83”
9. Test square root button:
Input 2.1 for first number, input 2.3 for second number. Click on the square root button. The result textview should “1st:1.45 2nd:1.52”
10. Test sin button:
Input 2.1 for first number, input 2.3 for second number. Click on the sin button. The result textview should display“1st:0.86 2nd:0.75”
11. Test cos button:
Input 2.1 for first number, input 2.3 for second number. Click on the cos button. The result textview should display“1st:-0.50 2nd:-0.76”
12. Test tan button:
Input 2.1 for first number, input 2.3 for second number. Click on the tan button. The result textview should display “1st:-1.71 2nd:-1.12”
13. Test modulo button:
Input 15 for first number, input 4 for second number. Click on the tan button. The result textview should display“3”


Unit Converter Test Cases:
Test Length Units:
User input “meter” for the first unit, “inch” for the second unit and “1000” for the value. The result will display 39370.079
Test Area Units:
User input “square kilometer” for the first unit, “square mile” for the second unit and “15” for the value. The result will display 5.792
Test Power Units:
User input “kilowatt” for the first unit, “horsepower” for the second unit and “110” for the value. The result will display 149.558
Test Pressure Units:
User input “pascal” for the first unit, “atmosphere” for the second unit and “70000” for the value. The result will display 0.691
Test Speed Units:
User input “km/h” for the first unit, “mph” for the second unit and “100” for the value. The result will display 62.137
Test Volume Units:
User input “gallon” for the first unit, “m^3” for the second unit and “14” for the value. The result will display 0.053
Test Weight Units:
User input “kg” for the first unit, “ounce” for the second unit and “0.5” for the value. The result will display 17.637
Test Temperature Units:
User input “fahrenheit” for the first unit, “celsius” for the second unit and “324” for the value. The result will display 162.222
		
Test for Corner Cases:
Two units not in the same category: User typed “meter” for the first unit, “pascal” for the second unit, The result textbox will show “invalid input”
User typed non-exist units: User typed “myUnit” for any of the units, The result textbox will show “invalid input”
Use typed one of the units and missed the other. The result textbox will show “invalid input”
User typed a unit with different spelling or abbreviation: User typed “m” for the first unit, “inches” for the second unit and “1000” for the value. The result textbox will show “39370.079”

Favorites Test Cases:
If there is no item in favorites:
Display an empty list
The user clicked add to favorite button in equation page
the equation will be added to favorites list
 A line of “Added To Favorites” will be displayed.
The app will jump to the favorites page.
The user clicked add to favorite button in equation page, The equation already exists in the favorite list.
The equation will be not be added to favorites list.
A line of “Equation Already Added” will be displayed
The user clicked clear all favorites button
All favorites will be cleared.
Click variable or constant
Search class opens and then runs
Variable or constant is in the search bar
Click equal sign
Equation class opens and runs
Equation is in text box



Derivative Calculator:
User input polynomial in a correct format. Input “1*x^2+2*x^3” should output “6*x^2+2*x”
User input any constants. Input “6” should output “0”.
User input not in the correct format regarded as “0”. Output “0”.
