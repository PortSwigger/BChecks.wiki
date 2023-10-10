## Useful Regular Expressions

### Removing the trailing / on a path
`regex_replace(base.request.url.path, "/$", "")}`

### Trimming a string to a specific length
To trim the _path_ variable to 42 characters, one can use: `"regex_replace({path}, ?<=^.{42}).*" , "")}``