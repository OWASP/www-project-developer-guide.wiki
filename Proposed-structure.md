This is the proposed structure of the new Developer Guide (Chapter Headings/Outline -> Shruti) :

* Audience
* Background
* Abstract
* Introduction
* SSDLC:
* Security requirements
  * Threat modeling (hive off to threat modeling material on OWASP)
  * Regulatory / statutory requirements
* Secure design
  * Secure coding guidelines
    * Authentication
      * User
      * Server
      * Password policy
    * Authorisation
      * Access control
      * Session management
      * JWT
      * SAML
    * Input data validation
    * Output data encoding
    * Data protection
      * Cryptographic practices
      * Communication security
      * Database security
    * Connection with backend
    * Canonicalisation
    * Insecure direct object references
    * Unvalidated redirects
    * JSON
    * Usage of DOM and functions
    * File management
    * Memory management
    * Error handling and logging
  * Secrets handling
    * Keys (generation, lifecycle management), secrets, API keys
  * Hashes 
    * File hashes, password hashes, salting, verification of hashes for integrity and signature
  * Session management	
  * Application spoofing, domain squatting, typo squatting
  * Fail secure
  * Logging
  * Exception / error handling
  * Content Security policy
  * TLS certificate management
* Image and container security
* Open source software security and licensing	
* Secure environment
  * System hardening
  * File systems and downloads
* Security testing / validation
* Security test cases (perhaps link it out to any existing OWASP material)
  * SAST
  * DAST
  * SCA (hive off to OWASP’s Dependency Tracker)
