This page is meant for tips and tricks not covered by the [README](This page is meant for tips and tricks not covered by the [README](https://github.com/innosat-mats/rac-extract-payload/blob/master/README.md)), or more verbose examples. Feel free to add your own tips and tricks, and to help us keep this up to date!

## Example of simple run:

### Single file

`rac -project temperature_dependence_test MyArchive1_20200511-205123_20200511-215139.rac` 

where the resulting output files are dumped into the directory `temperature_dependency_test`.

### Whole directory

`rac -project temperature_dependence_test 20200511_temperature_dependence/*.rac`

where the resulting output files are dumped into the directory `temperature_dependency_test`.