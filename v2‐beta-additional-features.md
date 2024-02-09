## v2-beta
This is the second iteration of the BCheck language, released in [Burp Suite Professional 2023.10.2](https://portswigger.net/burp/releases/professional-community-2023-10-2?requestededition=professional) in September 2023.

## New features
### Path-level BChecks
This will allow BChecks to be run on a path-level basis, i.e. executed once per path. E.g. if a host has audit items /example/alpha.php and /example/beta.php then a per path BCheck will only be executed once. Path level BChecks use the construct:

`given path then`

The [Path-level](https://github.com/PortSwigger/BChecks/blob/main/examples/exposed-backup-file.bcheck) BCheck template which checks for exposed backup files is an example of a path level BCheck.

### Insertion point base value
In insertion point-level BChecks, you can now access the insertion point base value using the pre-defined variable `insertion_point_base_value`.

You can see an example of this in [this](https://github.com/PortSwigger/BChecks/blob/main/other/tokens/jwt-none-algorithm.bcheck) BCheck.

### Raise issue and continue
You can now raise an issue through a BCheck without causing the check to finish execution. This can be useful with the `run for each` construct.

You can use this functionality with the `report issue and continue` syntax. You can see an example of this in [this](https://github.com/PortSwigger/BChecks/blob/604dfcc9dc20f7a54cd634fde309c6bb55e23f0a/examples/exposed-backup-file.bcheck) BCheck.

### Retrieving Burp's user-agent string
You can retrieve Burp's user-agent string within a BCheck using the pre-defined variable `user_agent`. This is useful when issuing raw requests.

### Setting the issue name
You can specify the name of the issue raised in a BCheck using the `name` attribute in the `report issue` block. This is useful when a single BCheck can raise multiple issues.

### Retrieving request query string
You can now retrieve the query string from the request being sent using the pre-defined variable `query_string`.

For an example, see [this BCheck](https://github.com/PortSwigger/BChecks/blob/604dfcc9dc20f7a54cd634fde309c6bb55e23f0a/other/Perl%20Jam%202%20-%20RCE.bcheck#L22).