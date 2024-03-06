## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
Pass-the-Hash (PtH)
Pass-the-Ticket (PtT)
Pass-the-Cache (PtC)
Pass-the-Certificate (PtCrt)
Over-Pass the Hash
Pass-the-Key
** Pass-the-ticket: Newer versions of Windows store password data in a construct called a ticket. Mimikatz provides functionality for a user to pass a Kerberos ticket to another computer and log in with that user’s ticket. It’s very similar to the pass-the-hash method.
** Pass-the-cache: Finally an attack that doesn’t take advantage of Windows! A pass-the-cache attack is generally the same as a pass-the-ticket, but this one uses the saved and encrypted login data on a Mac/UNIX/Linux system.
## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
- Restrict admin privileges. This can be done by limiting admin privileges to only users who need them.
- Disable password-caching. Windows caches password hashes that were recently used through their system registry. Mimikatz can then gain access to these cached passwords, which is why it’s important to change your default settings to cache zero recent passwords. This can be accessed through Windows Settings > Local Policy > Security Options > Interactive Logon.  
- Turn off debug privileges.
- Configure additional local security authority (LSA) protection.
## Things I want to know more about
Mimikatz

source: https://www.varonis.com/blog/what-is-mimikatz