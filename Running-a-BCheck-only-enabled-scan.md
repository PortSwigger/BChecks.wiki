# Running a BCheck only audit

There is a BCheck only [built-in audit configuration](https://portswigger.net/burp/documentation/scanner/scan-configurations/burp-scanner-built-in-configs) which can be used to configure an audit where only the currently enabled BChecks will be run.

To perform a BCheck only audit:
1. Ensure that the relevant BChecks have been loaded and are enabled. See [here](https://portswigger.net/burp/documentation/desktop/automated-scanning/bchecks) for details.
2. Open the scan launcher by clicking _New Scan > Webapp scan_ on the Dashboard to open the scan launcher.
3. Configure _Scan Details_ as appropriate.
4. Select _Scan Configuration_.
5. Select _Use a custom configuration_.
6. Click the _Select from library_ button.
7. Double click the _Audit checks - BChecks only_ entry from the list
8. Optionally configure any other scan details, e.g. resource pool settings or application login.
9. Click the OK button to close the launcher and initiate the scan.

Further details on the launching a scan be found [here](https://portswigger.net/burp/documentation/desktop/automated-scanning/webapp-scans/full-crawl-and-audit).


Note that if you are developing a BCheck, then it is recommended to use the [BSCode editor](https://www.youtube.com/watch?v=KgBQrx0Cy7s) as this will provide a shorter feedback loop.