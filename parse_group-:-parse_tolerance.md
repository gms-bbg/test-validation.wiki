## parse_tolerance
*  **value**: specifies the error tolerance used during validation
*  **type**: float
*  **default value**: ``null``
*  **valid values**: any integer value
*  **special cases**: ``null``, [``parse_precision``](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_precision) is used to calculate the ``parse_tolerance`` using the formula:
   ```python
   parse_tolerance = 10**(-parse_precision)
   ```
*  **special cases**: ``-1``, ``parse_tolerance`` is calculated based on the number of digits to the left of the decimal using the following formula:
   ```python
   if number_of_digits_on_the_left_hand_side > 4:
     parse_tolerance=10**(number_of_digits_on_the_left_hand_side - 14)
   ```
*  **notes**: none
*  **entry example**:
   ```json
   "parse_tolerance" : 1e-10
   ```