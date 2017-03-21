## regex_string
*  **value**: a regular expression string
*  **type**: string
*  **default value**: none
*  **valid values**: any valid string that conforms to [JSON specifications](http://www.json.org/)
*  **special cases**: none
*  **notes**: You must escape all escape characters. Meaning you must replace ``'\'`` with ``'\\'``
*  **entry example**: 
   ```json
   "regex_string" : "^(\\s*)WAVEFUNCTION NORMALIZATION =.*$"
   ```