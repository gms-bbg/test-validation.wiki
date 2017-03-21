# How to add a new parse group
1.  Create a new **\*.parsegroup** file in the [**\_parsegroup\_**](https://github.com/gms-bbg/test-validation/tree/master/_parsegroups_) folder.
2.  Append [**parse.inp**](https://github.com/gms-bbg/test-validation/blob/master/parse.inp#L57) with the path to the new **\*.parsegroup** you just created.

    _Don't forget to add a comma at the end of the previous **\*.parsegroup** file path._
3.  Copy the contents of [template.parsegroup](https://github.com/gms-bbg/test-validation/blob/master/_parsegroups_/template.parsegroup#L1-L58) over to the **\*.parsegroup** file you just created.
4.  Add/Remove [JSON objects](https://github.com/gms-bbg/test-validation/blob/master/_parsegroups_/template.parsegroup#L4-L56) within the **parse_group** array.

Several examples are provided at the bottom of the [Wiki page](https://github.com/gms-bbg/test-validation/wiki#examples).