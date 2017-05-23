## latest\_build

- Arguments: hash with settings values to filter by
- Return value: value of BUILD for the latests job matching the arguments

Returns the value of the BUILD setting of the latest (most recently created)
job that matchs the settings provided as argument. Useful to find the
latest build for a given pair of distri and version.

## latest\_jobs

- Return value: array of only the most recent jobs in the resultset

De-duplicates the jobs in the result set. Jobs are considered 'duplicates'
if they are for the same DISTRI, VERSION, BUILD, TEST, FLAVOR, ARCH and
MACHINE. For each set of dupes, only the latest job found is included in
the return array.
