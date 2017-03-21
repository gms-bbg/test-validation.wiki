## parse_precision
*  **value**: specifies the precision of the value being extracted
*  **type**: integer
*  **default value**: ``10``
*  **valid values**: any integer value
*  **special cases**: ``0``, precision used for ``"parse_type":"integer"``
*  **special cases**: ``-1``, precision is calculated based on the number of digits to the right of the decimal of the parsed value
*  **notes**: ``parse_precision`` will be used to determine [``parse_tolerance``](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_precision) if [``parse_tolerance``](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_precision) is not specified -
 using the formula:
   ```python
   parse_tolerance = 10**(-parse_precision)
   ```
*  **entry example**:
   ```json
   "parse_precision" : 10
   ```