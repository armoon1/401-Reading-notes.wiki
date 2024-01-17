## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
Some consideration:
Data-in-motion encryption through secure file transfer protocols like FTPS, SFTP, HTTPS, WebDAVs, AS2 over HTTPS, and OFTP (secured by SSL)
Data-at-rest encryption through OpenPGP
End-to-end encryption, which can be achieved through automation-enabling features known as [triggers].
2-factor authentication
Data integrity checking mechanisms that employ hash functions and digital signatures.
Built-in support for High Availability configurations, active-active and active-passive
Data Loss Prevention (DLP), which automatically detects the presence of sensitive data and take appropriate action (e.g. cancel the download or apply encryption)
## Explain how hashing verifies data integrity using non-technical terms.
Hashing for data integrity is like creating a unique fingerprint for your file. Imagine taking a snapshot of your document, turning it into a special code (hash), and comparing it later. If someone alters the file, even a tiny bit, the code changes, alerting you that the document isn't the same as before. It ensures your data stays unchanged and trustworthy.
## How is hashing and encryption different?
Hashing is like creating a unique summary (hash) of data, irreversible and used for verification. Encryption, on the other hand, involves transforming data with a key, making it unreadable, but it's reversible with the right key for secure communication or storage.
## Things I want to know more about:
Encryption/decryption, hashing

source: https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet
source: https://chat.openai.com/c/a1348826-b8f1-4594-abb8-788873938fc4 