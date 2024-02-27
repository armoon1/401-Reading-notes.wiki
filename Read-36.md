## Explain how a cross-site scripting attack works in non-technical terms.
A cross-site scripting attack tricks a website into running malicious code, allowing the attacker to manipulate what users see or do on that site, potentially accessing their data or even taking over their account.
## What are the three types of XSS attacks?
[Reflected XSS](https://portswigger.net/web-security/cross-site-scripting#reflected-cross-site-scripting), where the malicious script comes from the current HTTP request.
[Stored XSS](https://portswigger.net/web-security/cross-site-scripting#stored-cross-site-scripting), where the malicious script comes from the website's database.
[DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting#dom-based-cross-site-scripting), where the vulnerability exists in client-side code rather than server-side code.
## If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
If an attacker successfully exploits a XSS vulnerability, they could perform various malicious actions, including stealing users' sensitive information such as passwords or cookies, manipulating the content users see on the website, redirecting users to phishing sites, or even taking control of users' accounts to perform unauthorized actions.
## What are some security controls that can be implemented to prevent XSS attacks?
Input validation and sanitization
Output encoding, Content Security Policy (CSP), Use of security libraries and frameworks, HTTPOnly and Secure flags for cookies, Regular security training, Web application firewall (WAF), Browser security features
## Things I want to know more about
XSS attacks

source: https://portswigger.net/web-security/cross-site-scripting
source: https://chat.openai.com/c/e4f75e12-e6b6-4dd3-9e48-7d236c65c916