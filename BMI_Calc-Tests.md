1. Valid input (Normal Weight)
  * Function receives a set of inputs that, when calculated result in a BMI in the Normal Weight Category
  * Function's output is "This person's BMI is {BMI}, which is Normal Weight"

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): 125
  * Expected Output:
    * "This person's BMI is 22.7, which is Normal Weight"

2. Valid input (Underweight)
  * Function receives a set of inputs that, when calculated result in a BMI in the Underweight Category
  * Function's output is "This person's BMI is {BMI}, which is Underweight"

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): 50
  * Expected Output:
    * "This person's BMI is 9.1, which is Underweight"

3. Valid input (Overweight)
  * Function receives a set of inputs that, when calculated result in a BMI in the Overweight Category
  * Function's output is "This person's BMI is {BMI}, which is Overweight"

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): 140
  * Expected Output:
    * "This person's BMI is 25.4, which is Overweight"

4. Valid input (Obese)
  * Function receives a set of inputs that, when calculated result in a BMI in the Obese Category
  * Function's output is "This person's BMI is {BMI}, which is Obese"

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): 175
  * Expected Output:
    * "This person's BMI is 31.7, which is Obese"

5. Invalid feet parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: "wrongf"
    * inches: 3
    * weight(lbs): 125
  * Expected Output:
    * "Error, invalid input"

6. Invalid inches parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: 5
    * inches: "wrongi"
    * weight(lbs): 125
  * Expected Output:
    * "Error, invalid input"

7. Invalid weight parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): "wrongw"
  * Expected Output:
    * "Error, incorrect input"

8. Mathematical Correctness
  * In the process of executing the above 7 tests, we can assert whether the calculation performed within BMI_Calc is mathematically accurate