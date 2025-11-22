# public-file-exposure-finding

# Directory Listing Exposure – Security Research Write-Up

This repository showcases a real-world directory listing misconfiguration identified during authorized security testing.  
All details are fully anonymized as per responsible disclosure practices.  
No target name, URL, or identifiable information is included.

---

## 🔍 Vulnerability Summary

A directory listing configuration was found enabled on a target web application.  
The exposed directories allowed public browsing of files such as:

- CSS assets  
- Icon folders  
- JavaScript resources  
- Images  
- Other publicly hosted resources  

### Why This Matters

Directory listing can allow an attacker to:

- Enumerate files, folders, and internal structure  
- Identify framework versions  
- Discover sensitive or forgotten files  
- Gather intelligence for future attacks  
- Explore development or backup files, if present  

### Example Observed (Generic Screenshot)

> *(This is a recreated or sanitized version of the issue, not tied to any target.)*

![Directory Listing Example](assets/directory-listing.png)


---

## 🔧 Tools / Methods Used

- Manual browser testing  
- curl  
- dirsearch / gobuster  
- Basic reconnaissance techniques  

---

## 🛠 Impact & Risk Rating

**OWASP A05:2021 – Security Misconfiguration**  
Severity varies from **Low to Medium**, depending on file exposure.

---

## ✔️ Recommended Remediation

**Disable directory listing** at the server level.

### Apache

```apache
Options -Indexes

'''nginx
autoindex -off


**## Purpose of This Repository**

This write-up is part of my ongoing learning in:

Web Application Security
Reconnaissance & Enumeration
OWASP Top 10
Real-world vulnerability analysis
No exploitation or unauthorized access was performed.
Only publicly visible, scope-allowed content was reviewed.

## Responsible Disclosure Note : ##

This repository strictly follows cybersecurity ethics:

No target identity shared
No sensitive data exposed
No exploitation beyond authorized testing
The goal is educational learning, not identifying real systems.
