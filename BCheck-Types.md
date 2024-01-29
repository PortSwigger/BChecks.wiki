# Different Types of BCheck

BChecks can be categorized as either passive or active.

## Passive
These cannot issue requests and can only infer the presence of vulnerabilities based on the response provided to the seed request. 
A passive BChecks should use the construct:

`given response then`

The [Response-level (passive)](https://github.com/PortSwigger/BChecks/blob/main/examples/leaked-aws-token.bcheck) BCheck template which checks for a leaked AWS Access Key IDs is an example of a passive BCheck.

## Active
Active requests can issue additional requests to probe for specific vulnerabilities. They can be further broken down based on the granularity with which they are executed:

### Host Level
These will be executed once per host and use the construct:

`given host then`

The [Host-level](https://github.com/PortSwigger/BChecks/blob/main/examples/exposed-git-directory.bcheck) BCheck template which checks for exposed Git directories is an example of a host level BCheck.

### Path Level
These will be executed once per path. E.g. if a host has audit items /example/alpha.php and /example/beta.php then a per path BCheck will only be executed once. Path level BChecks use the construct:

`given path then`

The [Path-level](https://github.com/PortSwigger/BChecks/blob/main/examples/exposed-backup-file.bcheck) BCheck template which checks for exposed backup files is an example of a path level BCheck.

### Request Level
These will be executed once per audit item. Request level BChecks use the construct:

`given request then`

The [Log4Shell (collaborator)](https://github.com/PortSwigger/BChecks/blob/main/examples/log4shell.bcheck) BCheck template which checks for Log4Shell is an example of a request level BCheck.

### Insertion Point Level
These will be executed once per [insertion point](https://portswigger.net/burp/documentation/desktop/automated-scanning/results/audit-items/insertion-points) for each audit item. Insertion point level BChecks use the construct:



`given insertion point then`


Note that the insertion points can be filtered using additional keywords. See [here](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference#control-flow) for more details.

The [Insertion-point-level](https://github.com/PortSwigger/BChecks/blob/main/examples/suspicious-input-transformation.bcheck) BCheck template which checks for suspicious input transformation is an example of a insertion point level BCheck.