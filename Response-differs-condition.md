`{X} differs from {Y}` - Evaluates to True if response X differs from response Y.

When using _differs from_ a BCheck will analyze a variety of attributes across the entire request/response. If any of these differ then the actions specified in the BCheck will be triggered.

You can find a list of the attributes that will be analyzed [here](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/http/message/responses/analysis/AttributeType.html).
