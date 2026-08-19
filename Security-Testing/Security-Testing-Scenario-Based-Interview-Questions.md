# Security Testing – Scenario-Based Interview Questions

## 1. Authentication and Authorization

### Q1. A user can log in successfully, but after logout they can still access the application by pressing the browser Back button. How would you test this?

**Answer:**

I would verify whether the application invalidates the session correctly after logout.

I would:

1. Log in with valid credentials.
2. Navigate to a secured page.
3. Log out.
4. Press the browser Back button.
5. Refresh the page.
6. Try accessing the secured URL directly.
7. Verify that the application redirects to the login page.
8. Verify that the session/token is invalidated on the server side.

**E-commerce example:** After logging out, a customer should not be able to access order history or account information through browser history.

**Insurance example:** After an insurance agent logs out, previously opened customer policy information should not remain accessible.

**Connected Tech example:** After logout, vehicle information, remote commands, and subscription details should no longer be accessible.

---

### Q2. How would you test role-based access control?

**Answer:**

I would create users with different roles and verify that each role can access only the functionality permitted for that role.

| Role               | Expected Access              |
| ------------------ | ---------------------------- |
| Customer           | Own account and orders       |
| Insurance Customer | Own policies and claims      |
| Insurance Agent    | Assigned customer policies   |
| Admin              | Administrative functions     |
| Support User       | Limited customer information |

I would test:

* UI access
* Direct URL access
* API access
* Unauthorized operations
* Role manipulation
* Logout/login
* Expired sessions

---

## 2. Session Management

### Q3. How would you test session timeout?

**Answer:**

I would:

1. Log in.
2. Remain inactive for the configured timeout period.
3. Perform an operation.
4. Verify that authentication is required again.
5. Verify that sensitive data is not displayed after timeout.
6. Verify that the session token is invalidated.

**E-commerce example:** A customer leaves checkout open for an extended period. The application should safely handle the expired session without incorrectly submitting an order.

---

### Q4. What would you test if the application has a "Remember Me" option?

**Answer:**

I would verify:

* Authentication after browser restart.
* Secure storage of the authentication token.
* Logout invalidation.
* Password-change behavior.
* Access from another user on the same device.
* Session expiration.

---

## 3. Password Security

### Q5. How would you test a password reset feature?

**Answer:**

I would verify:

* Valid registered email/phone.
* Unregistered email/phone.
* Expired reset link.
* Reused reset link.
* Multiple reset requests.
* Password complexity rules.
* Old password no longer working.
* New password working.
* Reset token expiration.
* Token invalidation after successful reset.
* Sensitive information not appearing in URLs or logs.

**Insurance example:** A customer requests a password reset for an insurance portal. The reset link should be usable only by the intended customer and should expire appropriately.

---

## 4. SQL Injection

### Q6. How would you test for SQL injection as a QA?

**Answer:**

I would test input fields and APIs using approved security-testing techniques.

Potential targets include:

* Login fields
* Search fields
* Customer IDs
* Policy numbers
* Order IDs
* Vehicle identifiers
* Query parameters
* API request bodies

I would verify that malicious input cannot bypass authentication, expose database information, modify data, or cause unexpected application behavior.

---

### Q7. An e-commerce search field crashes when unexpected special characters are entered. What would you investigate?

**Answer:**

I would investigate:

* Input validation
* SQL injection possibilities
* Special-character handling
* Backend exceptions
* Search API failures
* Database query construction
* Error handling

I would capture the request/response, logs where permitted, reproduction steps, and severity before reporting the defect.

---

## 5. Cross-Site Scripting (XSS)

### Q8. How would you test for XSS?

**Answer:**

I would identify fields where user-controlled data is displayed later.

Examples:

* Product reviews
* Customer comments
* Insurance claim descriptions
* Profile names
* Support tickets
* Vehicle nickname fields

I would verify that user input is properly validated and encoded before being rendered.

**E-commerce example:** A product review should display submitted text as text rather than executing browser-side content.

---

## 6. Sensitive Data Exposure

### Q9. An insurance application displays a customer's complete SSN on the UI. What would you do?

**Answer:**

I would treat this as a potentially high-severity security/privacy defect.

I would verify:

* Whether the full SSN is actually required.
* Whether the value should be masked.
* Whether the API returns the complete SSN.
* Whether it appears in browser developer tools.
* Whether it appears in logs.
* Whether unauthorized users can retrieve it.

Expected behavior could be:

`XXX-XX-1234`

instead of exposing the complete value.

---

### Q10. How would you test whether sensitive information is exposed through APIs?

**Answer:**

I would inspect API responses for unnecessary sensitive fields.

For example, an insurance customer API should not unnecessarily return:

* Full SSN
* Password
* Authentication secrets
* Complete payment card information
* Internal security tokens

I would also verify authorization by attempting access using another user's identifier in an approved test environment.

---

## 7. API Security

### Q11. A customer changes an `orderId` in an API request and can see another customer's order. What type of issue is this?

**Answer:**

This is an authorization/access-control vulnerability, commonly associated with **Broken Object Level Authorization (BOLA)**.

Example:

```text
GET /orders/1001
```

The authenticated user changes it to:

```text
GET /orders/1002
```

If order `1002` belongs to another customer and its details are returned, authorization is not being properly enforced.

**E-commerce:** Customer A must never retrieve Customer B's order.

**Insurance:** A policyholder must not retrieve another customer's policy by changing a policy identifier.

**Connected Tech:** A vehicle owner must not retrieve another user's vehicle or subscription information by changing a vehicle identifier.

---

## 8. Payment Security

### Q12. How would you security-test an e-commerce checkout?

**Answer:**

I would verify:

* Authentication
* Authorization
* HTTPS/TLS
* Payment token handling
* Sensitive data masking
* Price manipulation
* Coupon manipulation
* Quantity manipulation
* Order ID manipulation
* Duplicate payment prevention
* Payment callback validation
* Session expiration
* Unauthorized order access

I would also verify that payment information is not unnecessarily stored or exposed.

---

### Q13. What happens if a customer modifies the product price in the browser before submitting an order?

**Answer:**

The backend must not trust the price received from the client.

I would modify the request in an approved test environment and verify that the server validates or recalculates the price using trusted backend data.

**Expected result:** The customer should be charged the legitimate product price rather than a manipulated client-side price.

---

## 9. File Upload Security

### Q14. An insurance application allows customers to upload claim documents. What security scenarios would you test?

**Answer:**

I would test:

* Allowed file types
* Disallowed file types
* File size limits
* Duplicate files
* Malicious filenames
* Special characters
* Unauthorized file access
* Direct URL access
* File download authorization
* Content-type validation
* Malware scanning
* Storage permissions

I would verify that one customer cannot access another customer's uploaded claim documents.

---

## 10. HTTPS and Transport Security

### Q15. What would you verify regarding HTTPS?

**Answer:**

I would verify:

* HTTP requests are redirected appropriately to HTTPS.
* Sensitive information is never transmitted over unsecured HTTP.
* Authentication credentials are protected.
* Secure cookie attributes are configured appropriately.
* APIs use secure transport.
* Certificate problems are handled appropriately.
* Sensitive information is not unnecessarily exposed through URLs.

**Connected Tech example:** Remote vehicle commands such as lock/unlock should use appropriately secured communication channels.

---

## 11. Security Testing in Mobile Applications

### Q16. How would you security-test a mobile application?

**Answer:**

I would verify:

* Secure authentication
* Session management
* Token storage
* Local data storage
* API communication
* TLS/certificate behavior
* Logout behavior
* Screenshot/background exposure where applicable
* Clipboard exposure
* Deep-link authorization
* Rooted/jailbroken-device behavior where required
* Sensitive information in application logs

**Connected Tech example:** The mobile application should not expose vehicle credentials, access tokens, or sensitive vehicle information through local storage or logs.

---

## 12. Deep Link Security

### Q17. A mobile application supports a deep link to an insurance policy. How would you test it?

**Answer:**

I would verify:

1. Open the deep link while logged out.
2. Verify authentication is required.
3. Log in as Customer A.
4. Open Customer B's policy deep link.
5. Verify authorization prevents access.
6. Test expired sessions.
7. Test modified identifiers.
8. Test the link after logout.

The application should enforce authorization regardless of how the user reaches the screen.

---

## 13. Brute Force Protection

### Q18. How would you test login brute-force protection?

**Answer:**

In an approved test environment, I would perform repeated failed login attempts and verify whether appropriate protections are applied.

I would check:

* Account lockout or progressive delay.
* Rate limiting.
* CAPTCHA where applicable.
* Security alerts.
* Appropriate error messages.
* Protection against automated attempts.
* Recovery/unlock behavior.

I would also verify that error messages do not unnecessarily reveal whether an account exists.

---

## 14. Error Message Security

### Q19. The application displays a database exception when invalid input is entered. What would you report?

**Answer:**

I would report it as a security and error-handling issue.

For example, exposing:

```text
SQL syntax error...
Database table...
Internal server path...
```

could reveal implementation details.

The application should provide a safe user-facing error while detailed technical information remains restricted to authorized logs.

---

## 15. URL Parameter Manipulation

### Q20. An e-commerce application uses this URL:

```text
/orders/12345
```

How would you test it?

**Answer:**

I would verify whether changing `12345` to another order ID exposes another customer's order.

I would test:

* Valid order ID
* Invalid order ID
* Another customer's order ID
* Deleted order
* Unauthorized order
* Large values
* Special characters
* Sequential IDs
* API equivalent of the same request

Authorization must be enforced on the backend.

---

## 16. Security Incident Scenario

### Q21. Production users report that they can see other customers' insurance policies. What would you do as a QA?

**Answer:**

I would treat this as a critical production security issue.

My approach would be:

1. Immediately communicate through the defined incident process.
2. Avoid accessing unnecessary customer data.
3. Capture only the minimum evidence required.
4. Identify affected API/UI flows.
5. Determine whether the issue is authentication or authorization related.
6. Work with developers to reproduce safely.
7. Support impact analysis.
8. Validate the fix.
9. Perform regression testing around related authorization flows.
10. Verify the issue cannot be reproduced through UI, API, mobile, or direct URLs.

---

## 17. Security Testing Across Different Domains

### Q22. How would your security-testing approach differ between Connected Tech, E-commerce, and Insurance applications?

**Answer:**

The fundamental security principles remain the same, but the business risks differ.

| Domain         | Important Security Areas                                                                 |
| -------------- | ---------------------------------------------------------------------------------------- |
| Connected Tech | Vehicle authorization, remote commands, VIN/vehicle access, subscriptions, mobile tokens |
| E-commerce     | Account security, payment, orders, coupons, customer data                                |
| Insurance      | Policy access, PII, claims, documents, customer/agent authorization                      |
| Banking        | Transactions, account access, payment authorization                                      |
| Healthcare     | Patient data, authorization, privacy, medical records                                    |

As a QA, I would prioritize security scenarios based on business impact, sensitive data, and potential customer impact.

---

## 18. Senior QA Scenario

### Q23. A developer says, "Security testing is the responsibility of the security team. QA does not need to test it." How would you respond?

**Answer:**

I would explain that specialized penetration testing may belong to the security team, but QA still has an important role in identifying security-related defects during functional and integration testing.

QA can identify:

* Unauthorized access
* Broken role permissions
* Session problems
* Sensitive information exposure
* Insecure error messages
* API authorization failures
* Data leakage
* Authentication problems

I would collaborate with the security team rather than treating security as completely separate from functional testing.

---

## 19. Real-Time Connected Tech Scenario

### Q24. You are testing a connected vehicle application. User A logs in and registers Vehicle A. By modifying the API request, you can retrieve Vehicle B's information. What would you do?

**Answer:**

I would immediately investigate authorization at the API level.

I would verify:

* Whether Vehicle B belongs to another user.
* Whether the API trusts the vehicle ID supplied by the client.
* Whether backend ownership validation exists.
* Whether the same issue exists through the mobile UI.
* Whether other vehicle operations are affected.
* Whether sensitive vehicle information is exposed.
* Whether remote commands could also be manipulated.

I would report this with high severity if unauthorized vehicle information or vehicle-control functionality is exposed.

---

## 20. Final Senior-Level Question

### Q25. How do you incorporate security testing into your normal QA process?

**Answer:**

I would integrate security checks throughout the SDLC rather than waiting until the end.

### Requirements

Identify:

* Sensitive data
* Authentication requirements
* Authorization rules
* Security-related acceptance criteria

### Test Planning

Include:

* Authentication testing
* Authorization testing
* Session testing
* Input validation
* API security
* Data protection

### Test Execution

Validate:

* UI
* APIs
* Database interactions
* Mobile application behavior
* Role permissions
* Negative scenarios

### Automation

Automate repeatable security-related checks such as:

* Unauthorized API access
* Role-based access
* Session validation
* Sensitive response-field detection
* Authentication regression

### Defect Management

Security defects should include:

* Clear reproduction steps
* Affected functionality
* Security impact
* Evidence
* Severity/priority
* Regression scope

### Final Principle

A strong QA engineer does not need to be a penetration-testing specialist to contribute effectively to application security.

The goal is to ensure that:

> **A user can access only the data and functionality they are authorized to access, and sensitive information is protected throughout the application lifecycle.**
