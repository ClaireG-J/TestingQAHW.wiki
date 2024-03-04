Note: The tests for this function utilize a Weak 2x1 boundary testing approach

Sub-domains:
-inf < A < 18.5
 18.5 <= B < 25  
 25 <= C < 30  
 30 <= D < inf  
Boundaries at B-lower/A-upper, C-lower/B-upper, D-lower/C-upper  (
2 ON per boundary, 1 OFF per boundary, 2 "inner" sections (one case each)

Test cases: (2 + 1)*3 + 2 = 11 total cases
E = 0.1

For each case:
* Function receives a BMI value as a parameter
* Function returns a string containing the category the BMI belongs to

1. B, lower OFF
* Input: 
  * BMI = 18.4
* Expected Output:
  * "Underweight"

2. A/B, lower ON 1
* Input: 
  * BMI = 18.5
* Expected Output:
  * "Normal Weight"

3. A/B, lower ON 2
* Input: 
  * BMI = 18.6
* Expected Output:
  * "Normal Weight"

4. B, inner
* Input:
  * BMI = 21.7
* Expected Output:
  * "Normal Weight"

5. B/C, upper OFF
* Input: 
  * BMI = 24.9
* Expected Output:
  * "Normal Weight"

6. B/C, upper ON 1
* Input: 
  * BMI = 25
* Expected Output:
  * "Overweight"

7. B/C, upper ON 2
* Input: 
  * BMI = 25.1
* Expected Output:
  * "Overweight"

8. C inner
* Input:
  * BMI = 27.5
* Expected Output:
  * "Overweight"

8. C/D, upper OFF
* Input: 
  * BMI = 29.9
* Expected Output:
  * "Overweight"

8. C/D, upper ON 1
* Input: 
  * BMI = 30
* Expected Output:
  * "Obese"

9. C/D, upper ON 2
* Input: 
  * BMI = 30.1
* Expected Output:
  * "Obese"