This python script keeps a record of all ancestors of one or more persons in a local database. These records are used to detect any changes (modify, create, delete) in the persons ancestors as registered in familytree.org.

Run the following at the command line interface:

`python3 checkancestors.py`

Checks all generations of all ancestors in familysearch.org and outputs any changes to the  (stdout) terminal (will prompt for username and password for accessing familysearch.org).

### Command Line Arguments

`-u`
`--username`

Familysearch username

`-p`
`--password`

Familysearch password

`-t`
`--type`

Ancestor type: patriline, matriline, bioline

`-o`
`--output`

Output file name, including absolute path information (fully qualifies filename).

