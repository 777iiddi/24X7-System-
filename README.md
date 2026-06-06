# TryHackMe - 24X7 System

## Overview

24X7 System is a web-based challenge that focuses on information disclosure and Server-Side Request Forgery (SSRF). The objective was to identify exposed information, enumerate the application, discover an internal-only endpoint, and leverage a vulnerable PDF export feature to access internal resources and retrieve the system flag.

---

## Skills Demonstrated

* Web Application Enumeration
* Information Disclosure Analysis
* Directory Enumeration
* SSRF Identification
* Burp Suite Request Manipulation
* HTTP Request Analysis
* Vulnerability Exploitation

---

## Enumeration

An initial Nmap scan was performed against the target host.

### Findings

* SSH service running on port 22
* Apache web server running on port 80
* robots.txt file discovered
* Backup directory referenced inside robots.txt

Screenshot:

`screenshots/01-nmap.png`

---

## Information Disclosure

The robots.txt file referenced a hidden backup file.

```text
/backup/chat.txt
```

Accessing the file revealed an internal conversation between administrators.

Key observations:

* A new PDF export feature had been deployed.
* An internal server was mentioned.
* The internal server was serving the system flag.
* Weak credential practices were referenced.

Screenshot:

`screenshots/02-chat-txt.png`

---

## Web Application Enumeration

Directory enumeration was performed against the web application.

Interesting discoveries:

```text
/internal
/server-info.php
```

Screenshot:

`screenshots/03-gobuster-enum.png`

---

## Internal Directory Enumeration

Further enumeration of the internal directory identified an additional page:

```text
/internal/admin.php
```

Screenshot:

`screenshots/04-ffuf-internal-enumeration.png`

---

## Access Restriction Verification

Direct access to the endpoint resulted in the following message:

```text
This page can only be accessed locally.
```

This indicated that the resource was restricted to localhost access.

Screenshot:

`screenshots/05-local-only-admin.png`

---

## Vulnerability Identification

While reviewing the application functionality, a PDF export feature was discovered.

The export feature accepted a URL parameter and generated a PDF report based on the supplied resource.

The original request targeted:

```text
http://127.0.0.1/server-info.php
```

This behavior suggested the presence of a Server-Side Request Forgery (SSRF) vulnerability.

---

## Exploitation

The request was modified to target the internal administrative page:

```http
POST /export2pdf.php HTTP/1.1
Host: TARGET

url=http%3A%2F%2F127.0.0.1%2Finternal%2Fadmin.php
```

The application successfully fetched the localhost resource and embedded the response into the generated PDF.

Request file:

`screenshots/06-burp-request-modification.txt`

---

## Flag Retrieval

The generated PDF contained the contents of the internal page and revealed the system flag.

Screenshot:

`screenshots/07-flag.png`

---

## Vulnerability Summary

| Vulnerability                      | Severity |
| ---------------------------------- | -------- |
| Information Disclosure             | Medium   |
| Server-Side Request Forgery (SSRF) | High     |

---

## Lessons Learned

* Sensitive information should never be exposed through robots.txt or backup files.
* Internal services should not trust localhost access alone.
* User-controlled URLs should be validated before server-side processing.
* SSRF vulnerabilities can be used to access otherwise unreachable internal resources.

---

## Tools Used

* Nmap
* Gobuster
* FFUF
* Burp Suite
* Browser Developer Tools

---

## Conclusion

This challenge demonstrated how multiple low-risk findings can be chained together to achieve successful exploitation. Information disclosure through a backup file provided critical clues, directory enumeration revealed hidden functionality, and an SSRF vulnerability ultimately enabled access to an internal-only administrative resource and retrieval of the flag.
