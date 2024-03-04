1. Valid input
  * Function receives a valid set of inputs for all 3 inputs
  * Function returns 0

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): 125
  * Expected Output:
    * "This person's BMI is 22.7, which is Normal Weight"

2. Invalid feet parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: "wrongf"
    * inches: 3
    * weight(lbs): 125
  * Expected Output:
    * "Error, invalid input"

3. Invalid inches parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: 5
    * inches: "wrongi"
    * weight(lbs): 125
  * Expected Output:
    * "Error, invalid input"

4. Invalid weight parameter
  * Function receives a set of input containing an invalid feet parameter
  * Function's output is an "Error, invalid input" message

  * Inputs:
    * feet: 5
    * inches: 3
    * weight(lbs): "wrongw"
  * Expected Output:
    * "Error, incorrect input"