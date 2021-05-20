```

Summarization of potential security risks and ways to mitigate those risks:
	
        Cross Site Scripting (XSS). XSS is an attack committed on a web application by applying JavaScript tags to
inputs. The input returns to the user’s browser where it executes whatever malicious content the attacker inserted.
This is a simple risk to mitigate, by not allowing HTML tags to return to the client or by converting all input
characters to their escaped counterparts.

        Insecure Direct Object References (IDOR). A direct object reference is an internal object that is exposed to
the user, such as a file or database key. An attacker can easily reference these objects to gain access to things
they should not have access to or perform malicious actions. To mitigate this risk, you should store data internally
and not rely on it being passed from the client through CGI parameters. At the very least you should be performing
user authorization consistently and correctly.

        Sensitive data exposure. Hackers can easily gain access to personal data via SQL injection or other types of
attacks. To mitigate this, sensitive user data should always be encrypted. Use HTTP Security (HTTPS) with a proper
certificate and Perfect Forward Secrecy (PFS) when data is in transit and never accept anything over non-HTTPS
connections. Store as little user data as possible and any data that is stored should be encrypted and all passwords
hashed.


Identify three ways we could improve the security of our product:

        There is some risk of cross site scripting when the user enters their name for chat. By adding a small piece
of code any HTML that is attempted to be injected can be stripped from the input. In addition, since a database will
be implemented, there is a risk of SQL injection. No personal information should be stored in the database, so no
valuable data is at risk of being stolen. Team members should test the site often as well to ensure there is no
suspicious non-intended events that could be occurring due to malicious activity. Other than the above stated weak
points, the website should be secure from any obvious attacks.


                                                         References

Gorrie, M. (n.d.). Sensitive data exposure: What is it and how it's different from a data breach. Official
        Site. https://us.norton.com/internetsecurity-privacy-sensitive-data-exposure-how-its-different-
        from-data-breach.html#:~:text=Sensitive%20data%20exposure%20occurs%20when,attacker%20accesses%
        20and%20steals%20information.

Kalman, G. (2014, May 29). 10 Most Common Web Security Vulnerabilities. Toptal Engineering Blog.
        https://www.toptal.com/security/10-most-common-web-security-vulnerabilities#CommonMistake_XSS.

What is Cross-site Scripting and How Can You Fix it? Acunetix. (2020, July 14).
        https://www.acunetix.com/websitesecurity/cross-site-scripting/.

```