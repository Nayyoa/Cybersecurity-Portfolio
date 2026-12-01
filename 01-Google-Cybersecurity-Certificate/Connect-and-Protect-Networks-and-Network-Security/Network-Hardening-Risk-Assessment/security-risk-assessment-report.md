# Security Risk Assessment Report

## Part 1: Select up to three hardening tools and methods to implement

Following the recent data breach and the identification of four major security vulnerabilities, the organization should implement the following network hardening practices:

1. **Implement multifactor authentication (MFA):** Require employees and administrators to verify their identities using multiple authentication factors before accessing organizational systems and sensitive data.

2. **Establish and enforce strong password policies:** Prohibit password sharing, replace default administrative credentials, require strong and unique passwords, and implement controls against repeated unsuccessful login attempts.

3. **Configure and regularly maintain firewall rules:** Establish inbound and outbound traffic filtering rules to prevent unauthorized network access and restrict suspicious traffic.

## Part 2: Explain your recommendations

### Multifactor authentication (MFA)

Implementing MFA provides an additional layer of security beyond traditional password-based authentication. Even if a malicious actor obtains an employee's password, an additional authentication factor would be required to access the organization's systems.

This measure reduces the risk of unauthorized access, credential-based attacks, and account compromise. It also makes password sharing less effective.

MFA should be enforced continuously across employee and administrative accounts, particularly those with access to sensitive customer information.

### Strong password policies

Establishing and enforcing strong password policies reduces the likelihood of unauthorized access through compromised, weak, shared, or default credentials.

The organization should immediately replace the default database administrator password, prohibit password sharing, and require employees to use strong and unique passwords. Account lockout or rate-limiting mechanisms should also be implemented to mitigate brute-force attacks.

Password policies should be enforced continuously and reviewed regularly. Passwords should be changed immediately whenever compromise is suspected or confirmed.

### Firewall configuration and maintenance

Configuring firewall rules allows the organization to control incoming and outgoing network traffic. Only authorized and necessary connections should be permitted, while unauthorized or suspicious traffic should be blocked.

This measure reduces the organization's exposure to external threats, unauthorized access, and potential data exfiltration.

Firewall rules should be implemented immediately, monitored continuously, and reviewed regularly. Configurations should also be updated following security incidents, infrastructure changes, or the identification of new threats.
