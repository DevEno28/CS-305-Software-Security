# CS 305 Software Security

## Artifact
**Artemis Financial – Practices for Secure Software Report (Project Two)**
This report documents how I refactored Artemis Financial's web application to add a SHA-256 checksum, a self-signed certificate, HTTPS, and secondary static testing with OWASP to enhance the security.

## Reflection

### The client and its software requirements
My client was Artemis Financial, a consulting company that creates specialized financial plans covering savings, retirement, investments, and insurance. Artemis Financial has a public website and wanted to modernize its operations while protecting client data and financial information. The company asked me to add a file verification step, and a checksum to its website to secure the communication between the client and the server so data could not be read or altered in transit.

### What I did well and why secure coding matters
I followed a my own set process. I reviewed the app against the vulnerability assessment process flow, manually reviewed the code, and ran a static dependency scan instead of making assumptions of vulnerabilities based on the existing dependencies. In the manual review I found syntax, logic, and security issues. These included an endpoint that did not exist, placeholder SSL settings that would keep the server from starting, an outdated scanning plugin, and no protection against stack traces leaking to users. The scan showed that the outdated Spring Boot 2.2.4 framework brought in 254 known vulnerabilities through libraries such as Tomcat and Spring Framework. Coding securely matters because one vulnerability can put a company's customers, data, and reputation at risk. For a financial company, software security protects client trust, helps meet legal and regulatory requirements, and avoids the cost of breaches. Security is part of the company's overall model.

### What was challenging or helpful
The most challenging part was working through the dependency-check results, since the report lists hundreds of vulnerabilities, and it took careful review to separate the vulnerabilities I could have caused from the ones already existing in the app. It also took some troubleshooting to get the updated plugin working with my NVD API key properly. The most helpful part was the vulnerability assessment process flow diagram, because it broke security into an easy to follow step by step process.

### How I increased layers of security
I added security in layers so that each one protects the data even if another fails:
- Integrity: a SHA-256 checksum endpoint, so the client can verify data was not changed.
- Confidentiality and authentication: a self-signed RSA 2048-bit certificate created with Java keytool, with the application converted from HTTP to HTTPS on port 8443 and limited to TLS 1.2 and 1.3.
- Error handling: stack traces are not sent to users, and failures return a generic message.
- Input/output safety: a static, server-side data string with HTML output encoding to prevent cross-site scripting.

In the future I would keep using the vulnerability assessment process flow along with OWASP Dependency-Check, and the CVE/NVD databases. I would decide on what should be fixed based on severity (CVSS scores and known-exploited status) and on the risk to the client's data.

### How I made sure the code was functional and secure
I compiled and ran the refactored application, confirmed the server started over HTTPS, and loaded `https://localhost:8443/hash` in my Edge browser to verify the secure connection and checksum. I added JUnit tests, including a known answer test that checks my SHA-256 output against the NIST test vector. All tests passed with a successful Maven build. To check for new vulnerabilities, I reran Dependency-Check after refactoring and confirmed that my new code used only the Java standard library and existing Spring classes. I added no new dependencies, so all reported vulnerabilities came from the original applications data.

### Resources, tools, and practices for the future
- OWASP Dependency-Check and the National Vulnerability Database
- Java keytool for certificates and keystores
- NIST FIPS 180-4 for approved hash algorithms
- Spring Boot SSL configuration in `application.properties`
- Do not write my own cryptography, keeping everything updated, encoding output, and good error handling.

### What I would show employers
I would show the Practices for Secure Software Report and the refactored code as evidence that I can do a real security check and perform real time fixes, put encryption and secure communication into practice, and verify my work with testing and static analysis. It shows I can explain security decisions clearly to a client.
