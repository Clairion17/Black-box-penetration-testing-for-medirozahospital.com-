# Black-box-penetration-testing-for-medirozahospital.com-
Web Application Penetration Testing Report: Mediroza Hospital

Target: "medirozahospital.com"
Assessment Type: Authorized Web Application Security Assessment
Testing Environment: Kali Linux
Tools Used: cURL, WhatWeb, Web Browser, NetworkWalks Password Cracker, NetworkWalks Hash Calculator
Assessment Focus: Reconnaissance, information disclosure, authentication security, SQL injection indicators, exposed files, and PDF document security.

---

1. # Executive Summary

This project involved a security assessment of the Mediroza Hospital web application, conducted within the stated authorized testing scope.

The objective was to identify security weaknesses that could potentially expose sensitive information, compromise user authentication, or allow unauthorized access to patient documents.

The assessment identified multiple security weaknesses, including:

- Information disclosure through the web application's responses.
- Exposure of an old directory containing a database backup.
- SQL error messages displayed on the patient login page.
- An apparent SQL injection vulnerability in the authentication interface.
- Weak authentication credentials.
- Inadequate protection of PDF documents.
- Recoverable passwords associated with encrypted PDF reports.

The investigation demonstrated how weaknesses across different components of a web application can combine to create a significant security risk.

Of particular concern was the exposure of medical documents and database information. In a healthcare environment, such exposure could compromise patient confidentiality, undermine trust, and create regulatory and legal consequences.

Overall Risk Assessment: CRITICAL

This rating reflects the potential combined impact of the observed vulnerabilities. Individual findings require further controlled validation to establish their precise severity and exploitability.

---

# 2 Objectives of the Assessment

The assessment was designed to:

1. Identify the web server and technologies powering the target website.
2. Examine the server's HTTP response and configuration information.
3. Identify exposed or outdated directories.
4. Investigate potential information disclosure.
5. Assess the security of the patient login interface.
6. Identify indications of SQL injection.
7. Evaluate the protection applied to patient PDF reports.
8. Examine the effectiveness of PDF password protection.
9. Document findings and recommend appropriate security improvements.

---

# 3. Methodology and Technical Findings

The assessment followed a structured penetration testing workflow.

Phase 1: Initial Reconnaissance Using cURL

Tool: cURL
Target: "https://medirozahospital.com"

The initial stage involved examining the HTTP response from the website using cURL.

The purpose was to understand how the web server responded to a request and identify useful information from its HTTP headers.

The captured response showed:

- HTTP/2 200 OK status.
- Content-Type: text/html.
- Server: LiteSpeed.
- LiteSpeed-related server technology.
- Last-modified and content-length information.

Observation:

The website successfully responded to the request. The response headers disclosed information about the underlying server technology.

Security implication:

Server identification information can help an attacker understand the technology stack and narrow down potential areas requiring security assessment.

Recommendation:

Review HTTP response headers and minimize unnecessary technology disclosure. Ensure server software and associated components are regularly updated.

Evidence: Original PDF, page 11.

Phase 2: Technology Enumeration Using WhatWeb

Tool: WhatWeb

Following the initial HTTP inspection, WhatWeb was used to identify technologies associated with the target website.

The scan identified several technologies and components, including:

- Apache HTTP Server.
- WordPress.
- Bootstrap.
- jQuery.
- Google Tag Manager.
- HTML5.
- WordPress Download Manager.
- Additional JavaScript and web application components.

The results also displayed information about the server and associated technologies.

Observation:

The website exposed information about its technology stack, including its content management system and associated components.

Security implication:

Technology enumeration provides useful information during security assessments. Outdated or improperly configured components may introduce vulnerabilities that require further investigation.

However, identifying a technology does not automatically establish that it is vulnerable.

Recommendation:

- Maintain an updated inventory of web technologies.
- Remove unused plugins and components.
- Regularly update WordPress and its extensions.
- Conduct vulnerability assessments on identified components.
- Disable unnecessary information disclosure.

# Evidence: Original PDF, page 1.

Phase 3: Discovery of an Exposed Legacy Directory

During further website enumeration, an old directory associated with the website was discovered.

The directory contained an exposed database backup file:

"/old/mediroza_db_backup_2019.sql"

The backup was accessible through the browser, and its contents were visible.

The exposed file contained database-related information, including fields associated with staff records and contact information.

Observation:

A legacy database backup was accessible through the public web directory without adequate access restrictions.

This represented an information disclosure vulnerability.

Security implication:

Database backups may contain sensitive information, including personal details, account information, internal records, and other confidential data.

When backups are accessible through public web directories, individuals may obtain information that should never be publicly available.

In this assessment, the exposed backup presented a serious confidentiality risk.

Recommendation:

- Immediately remove database backups from publicly accessible directories.
- Store backups outside the website's document root.
- Restrict access to backup storage.
- Encrypt sensitive backups.
- Implement appropriate access controls.
- Establish a secure backup retention and deletion policy.
- Review historical backups for exposed credentials and personal information.

Evidence: Original PDF, page 9.

Phase 4: Patient Login Interface Assessment

The next stage involved examining the patient login interface.

The login page was located at:

"/patient/login.php"

During the assessment, an input-related SQL error message was displayed on the login page.

The error referenced a MySQL query and indicated a syntax problem.

Observation:

The application exposed database error information directly to the user interface.

This suggested inadequate input validation and error handling.

Security implication:

Detailed database error messages can disclose information about the application's database technology and query processing.

They may also help identify potential SQL injection weaknesses.

Recommendation:

- Implement parameterized database queries.
- Validate and sanitize user input.
- Disable detailed database error messages in production.
- Display generic authentication errors to users.
- Record technical errors securely in server-side logs.
- Apply least-privilege permissions to database accounts.

# Evidence: Original PDF, page 4.

Phase 5: SQL Injection and Authentication Weakness Assessment

Further examination of the patient login interface revealed an apparent SQL injection weakness.

A specially crafted authentication input produced behavior consistent with an authentication query being improperly handled.

The screenshots show an SQL-related input being submitted through the username field, followed by access to the patient portal.

Observation:

The behavior suggested that user-supplied input was not being safely handled before being incorporated into database operations.

The successful progression to the patient portal indicated a serious authentication control weakness.

Security implication:

SQL injection vulnerabilities can potentially allow unauthorized database access, authentication bypass, or exposure of confidential information, depending on the affected query and database permissions.

In a healthcare application, this creates a particularly serious risk because patient information requires strict confidentiality.

Recommendation:

1. Replace dynamically constructed SQL queries with prepared statements.
2. Use parameterized queries for every user-controlled database operation.
3. Implement secure authentication and session management.
4. Apply account lockout or rate-limiting controls.
5. Avoid revealing database errors through the login interface.
6. Conduct a secure code review of authentication-related functionality.
7. Review database permissions and restrict access to only necessary operations.

Evidence: Original PDF, page 5.

Phase 6: Patient Portal and Document Exposure

Following the authentication assessment, the patient portal was accessible.

The portal displayed a list of patient report documents in PDF format.

The evidence showed three separate report entries, with dates and encrypted PDF indicators.

This demonstrated that patient documents were accessible through the portal.

The PDF files appeared to have password protection, meaning that access to the portal and access to the document contents were separate security layers.

Observation:

The application provided access to patient report files, but the effectiveness of the document-level password protection required further assessment.

Security implication:

If authentication controls are weak, unauthorized individuals may gain access to documents that are intended for authenticated patients.

Document encryption alone cannot compensate for a vulnerable authentication system.

Recommendation:

- Enforce strong authentication before granting access to medical reports.
- Verify that each patient can access only their own records.
- Implement server-side authorization checks for every document request.
- Use unpredictable document identifiers.
- Encrypt sensitive documents using modern encryption standards.
- Maintain audit logs of document access.
- Implement secure session expiration and logout functionality.

Evidence: Original PDF, page 8.

Phase 7: PDF Password Security Assessment

Tool: NetworkWalks Password Cracker

The assessment proceeded to examine the password protection applied to the PDF reports.

The NetworkWalks Password Cracker was used to evaluate the strength of the PDF passwords.

The screenshots demonstrated successful password recovery for two PDF files.

The recovered passwords were weak and easily guessable.

The evidence showed successful recovery messages, indicating that the document protection could be defeated through password guessing.

Observation:

The PDF documents relied on weak passwords, making their protection inadequate against dictionary-based password recovery attempts.

Security implication:

Weak document passwords can expose confidential information even when the documents are encrypted.

If an attacker obtains an encrypted document and its password is easily guessable, the document's confidentiality is significantly reduced.

Recommendation:

- Avoid simple or commonly used passwords.
- Use strong, randomly generated passwords where document-level encryption is required.
- Use modern PDF encryption settings.
- Avoid relying on PDF passwords as the only security measure.
- Restrict document access through server-side authorization.
- Review and replace weak passwords on existing documents.

Evidence: Original PDF, pages 6 and 7.

Phase 8: PDF Hash Extraction Using NetworkWalks Hash Calculator

Tool: NetworkWalks Hash Calculator

The next stage involved examining the encryption information associated with a PDF report.

The PDF was submitted to the NetworkWalks Hash Calculator, which extracted a password-verification hash in a format compatible with password-recovery tools.

The screenshot specifically showed the extraction of a PDF hash associated with "patient_report_1.pdf".

Observation:

The tool successfully extracted the PDF password hash.

This demonstrated that the document's password protection could be subjected to offline password-strength testing.

Security implication:

When an encrypted document is obtained, an attacker may attempt password recovery without repeatedly interacting with the original website.

Weak passwords make this process considerably easier.

Recommendation:

- Use strong document encryption and sufficiently complex passwords.
- Generate passwords using secure random methods.
- Protect the storage and distribution of encrypted documents.
- Limit unnecessary exposure of downloadable documents.
- Implement access monitoring and document-download auditing.

Evidence: Original PDF, page 10.

---

4. Summary of Findings

ID| Finding| Risk
F01| Server and technology information disclosure| Low
F02| Exposed legacy database backup| Critical
F03| Database error disclosure on login page| Medium
F04| Apparent SQL injection/authentication weakness| Critical
F05| Weak authentication controls| High
F06| Patient document exposure| Critical
F07| Weak PDF passwords| High
F08| Extractable PDF password hashes| Medium

Risk ratings are preliminary assessments based on the available evidence and potential impact. A complete validation exercise is required to confirm individual severity ratings.

---

5. Overall Risk Analysis

Critical Risk: Patient Information Confidentiality

The combination of the exposed database backup, authentication weaknesses, and patient document exposure presents a significant risk to the confidentiality of healthcare information.

Potential consequences include:

- Unauthorized access to patient information.
- Exposure of confidential laboratory reports.
- Exposure of personal and administrative records.
- Privacy violations.
- Reputational damage.
- Legal and regulatory consequences.

High Risk: Authentication and Document Security

Weak authentication controls and easily recoverable PDF passwords reduce the effectiveness of the security mechanisms intended to protect patient information.

Medium Risk: Information Disclosure

The exposure of database errors and server technology information provides additional intelligence that could support further security investigations.

---

6. Consolidated Recommendations

The following improvements should be prioritized.

Priority 1: Immediate Security Remediation

1. Remove the exposed legacy database backup from public access.
2. Investigate the apparent SQL injection vulnerability.
3. Review and secure the patient authentication mechanism.
4. Audit access to patient documents.
5. Determine whether confidential records were accessed by unauthorized individuals.
6. Rotate any credentials found in exposed backups.

Priority 2: Application Security Improvements

1. Implement prepared SQL statements.
2. Apply secure input validation.
3. Introduce stronger password policies.
4. Implement multi-factor authentication for administrative accounts.
5. Apply role-based access control.
6. Secure patient document retrieval.
7. Improve session management.

Priority 3: Infrastructure and Monitoring

1. Regularly update server software and application dependencies.
2. Remove unnecessary services and outdated components.
3. Store database backups securely.
4. Implement continuous vulnerability assessments.
5. Introduce centralized security logging.
6. Monitor suspicious authentication and document-download activity.
7. Conduct periodic penetration testing.

---

7. Lessons Learned

This assessment demonstrated several important cybersecurity principles.

1. Reconnaissance is important.

Understanding the technologies used by a website helps identify areas that require further security assessment.

2. Exposed backups can create serious security risks.

A single publicly accessible backup file may expose information that an organization considers confidential.

3. Input validation is not enough without secure database queries.

Applications must use parameterized queries to prevent user input from being interpreted as executable SQL.

4. Authentication and authorization are different.

Successfully logging into a portal does not establish that the user should have access to every document stored within it.

5. Encryption is only as strong as its implementation and password security.

Weak PDF passwords can undermine the confidentiality that document encryption is intended to provide.

6. Security must be implemented in layers.

The assessment demonstrated how multiple weaknesses can combine to expose sensitive information.

---

8. Conclusion

The security assessment of Mediroza Hospital demonstrated several weaknesses affecting the website's information disclosure, authentication, database security, and document protection mechanisms.

The most significant observations were the publicly accessible legacy database backup, SQL injection indicators on the patient login page, and inadequate protection of patient PDF documents.

The assessment further demonstrated that weak document passwords could be recovered using password-assessment tools and that PDF password hashes could be extracted for security testing.

These findings highlight the importance of implementing secure coding practices, strong authentication, proper access controls, secure backup management, and effective document encryption.

Healthcare organizations must treat the confidentiality and integrity of patient records as a fundamental security requirement.

Final Assessment: The observed issues warrant immediate investigation and remediation, followed by a controlled retest to verify that the identified weaknesses have been resolved.

---

9. Tools Used

Tool| Purpose
Kali Linux| Security testing environment
cURL| HTTP response and header inspection
WhatWeb| Website technology enumeration
Web Browser| Patient portal and exposed resource assessment
NetworkWalks Password Cracker| PDF password-strength assessment
NetworkWalks Hash Calculator| PDF password-hash extraction

---

10. Evidence Documentation

The original assessment contained 11 pages of screenshots.

Evidence| Original PDF Page| Description
E01| 11| Initial HTTP response using cURL
E02| 1| Technology enumeration using WhatWeb
E03| 9| Exposed legacy database backup
E04| 4| SQL error displayed on patient login page
E05| 5| Authentication input assessment
E06| 8| Patient portal displaying PDF reports
E07| 6–7| PDF password recovery results
E08| 10| PDF password-hash extraction
E09| 2–3| Sample pathology report screenshots

Evidence handling note: Patient names, medical results, credentials, database records, and other personally identifiable information have intentionally been excluded from this public report. Original screenshots should be securely retained as restricted assessment evidence and redacted before publication.

---

Disclaimer

This report documents a security assessment described as having been conducted with authorization. It is intended for educational and defensive cybersecurity purposes.

The observations and risk ratings are based on the available assessment screenshots and have not been independently validated against the live application.

No sensitive patient information, recovered passwords, or confidential database contents should be published in the public project repository.

Further testing should only be conducted with explicit authorization and within the agreed scope.
