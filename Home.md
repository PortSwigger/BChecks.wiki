Welcome to the BChecks wiki!

## FAQ
1. What are BChecks?
See this [blog post](https://portswigger.net/blog/bchecks-houston-we-have-a-solution) for an introduction. You can also watch our Burp Suite Short on [YouTube](https://www.youtube.com/watch?v=NaiQMJk4nus).

2. Do BChecks have a formal grammar?
Yes! You can find the BNF for the v1-beta BCheck grammar [here](https://github.com/PortSwigger/BChecks/wiki/BChecks-V1%E2%80%90Beta-grammar-definition). If you require the BNF for the v2-beta support, you can [email PortSwigger support](mailto:support@portswigger.net?subject=BCheck%20v2-beta%20BNF).

3. Where can I find the BCheck documentation?
You can find the documentation [here](https://portswigger.net/burp/documentation/scanner/bchecks).

4. Why do you not support Nuclei templates?
This was nicely explained [here](https://twitter.com/TomLefley/status/1668256067015397376?s=20).

5. How do I find or manipulate request data using a regular expression?
You can find some example RegEx's that people have found useful [here](https://github.com/PortSwigger/BChecks/wiki/RegEx)

6. What are the different types of BCheck?
The different type are determined by the _given... then_ construct. More details can be found [here](https://github.com/PortSwigger/BChecks/wiki/BCheck-Types).

7. How can I develop my BChecks?
As BChecks are text-based, you can use any text editor. However, for a richer development environment, you can use the [BSCode editor](https://www.youtube.com/watch?v=KgBQrx0Cy7s) within Burp Suite Professional.

8. Can I run a scan that only uses BChecks?
There is a built in BCheck only configuration. See [here](https://github.com/PortSwigger/BChecks/wiki/Running-a-BCheck-only-enabled-scan) for more details.