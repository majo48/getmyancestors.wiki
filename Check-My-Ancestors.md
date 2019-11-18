This python script keeps a record of all ancestors of one or more persons in a local SQLite database. These database records are used to detect any changes (modify, create, delete) in the persons ancestors as registered in familytree.org. 

A change is flagged by any deviation between the current FamilySearch record and the latest record in SQLite database. This includes any ancestor's personal, marriage or child data.

Run the following at the command line interface:

`python3 checkmyancestors.py`

Checks all generations of all ancestors in familysearch.org and outputs any changes to the  (stdout) terminal (will prompt for username and password for accessing familysearch.org).

### Command Line Arguments

`-u`
`--username`

The Familysearch username (no defaults).

`-p`
`--password`

The Familysearch password (no defaults)

`-i`
`--individual`

The FamilySearch ID for one individual (default: the personId of 'username')

`-t`
`--type`

The ancestor type: patriline, matriline, bioline (default)

`-o`
`--output`

The output file name, including absolute path information (fully qualified filename). The stdout information (see above) is redirected to this file.

