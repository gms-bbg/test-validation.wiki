## Contents:
```
\---test-validation
    \---_parsegroups_
    |   +---*.parsegroup (contains parsing information for a group)
    +---parse.inp (contains list (and ordering) of *parsegroup files used for validation)
    +---checkgms.py (main driver)
    +---checkgms_parsers.py (defines parser() routine)
    +---checkgms_stable.py (defines checkgms(), parse(), and validate() routines)
    +---checkgms-utils.py (defines several helper routines)
    \---*remaining folders* (collection of inputs and log files)
```

## How to:
* [add a new parse group](https://github.com/gms-bbg/test-validation/wiki/How-to-add-a-new-parse-group)

## List of available parse_group key-value pairs:
* [**regex_string**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-regex_string)
* [**parse_name**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_name)
* [**parse_case_sensitive**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_case_sensitive)
* [**parse_type**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_type)
* [**parse_precision**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_precision)
* [**parse_tolerance**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_tolerance)
* [**parse_value_index**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_value_index)
* [**parse_line_offset**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_line_offset)
* [**parse_instance**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_instance)
* [**parse_required**](https://github.com/gms-bbg/test-validation/wiki/parse_group--:-parse_required)
* [**parse_recipe**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_recipe)
* [**parse_multiple_instances**](https://github.com/gms-bbg/test-validation/wiki/parse_group--:-parse_multiple_instances)
* [**parse_multiple_lines**](https://github.com/gms-bbg/test-validation/wiki/parse_group--:-parse_multiple_lines)
* [**parse_multiple_label**](https://github.com/gms-bbg/test-validation/wiki/parse_group-:-parse_multiple_label)

## Parse recipes:
* [**firstinstance_firstindex**](https://github.com/gms-bbg/test-validation/wiki/parse_recipe-:-firstinstance_firstindex)
* [**firstinstance_lastindex**](https://github.com/gms-bbg/test-validation/wiki/parse_recipe-:-firstinstance_lastindex)
* [**lastinstance_firstindex**](https://github.com/gms-bbg/test-validation/wiki/parse_recipe-:-lastinstance_firstindex)
* [**lastinstance_lastindex**](https://github.com/gms-bbg/test-validation/wiki/parse_recipe-:-lastinstance_lastindex)

## Examples:
* [parsing with no line offset](https://github.com/gms-bbg/test-validation/wiki/Example-:-Parsing-with-no-line-offset)
* [parsing with a line offset](https://github.com/gms-bbg/test-validation/wiki/Example-:-Parsing-with-a-line-offset)
* [using **parse_multiple_instances**](https://github.com/gms-bbg/test-validation/wiki/Example-:-Using-parse_multiple_instances)
* [using **parse_multiple_lines**](https://github.com/gms-bbg/test-validation/wiki/Example-:-Using-parse_multiple_lines)
* [parsing an array](https://github.com/gms-bbg/test-validation/wiki/Example-:-Parsing-an-array)
