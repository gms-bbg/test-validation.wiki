## parse_value_index
*  **value**: specifies the index of the of the value to use when more than one value is extracted
*  **type**: integer
*  **default value**: ``0``
*  **valid values**: any integer value.
*  **notes**: Python array notation is used.
   * a value of ``-1`` refers to the last index element.
   * a value of ``-2`` refers to the second-to-last index element.
   * a value of ``null`` will extract an array if [``parse_type``](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_type) is ``float_array``.
*  **entry example**:
   ```json
   "parse_value_index" : 0
   ```