## You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.
As a Malware Analyst, I analyze and understand malicious software to protect computer systems. My responsibilities include examining malware code, staying updated on new threats, and developing detection and removal methods. Ultimately, I work to keep systems safe from cyber threats and outsmart cybercriminals.
## What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?
Step 1: Obtain the malware by capturing it in an uncompressed format, using tools like HoneyDB.
Step 2: Set up a malware lab, using virtual machines (VMs) to create a safe testing environment.
Step 3: Install necessary analysis tools, such as Cuckoo Sandbox, within the VMs.
Step 4: Establish a baseline of the operating environment before activating the malware to observe its impact.
Step 5: Conduct the investigation, dismantling the malware and utilizing manual and automated techniques.
Step 6: Document the findings comprehensively, consolidating information on the malware's behavior and interaction patterns.
## You are tasked with analyzing a new malware sample. Which type of malware analysis would you conduct first and why?
Dynamic malware analysis. Because dynamic analysis allows the malware to play itself out in a controlled environment while observing its behavior. VMs are critical when conducting dynamic analysis, as it is likely that the malware will cause irreparable damage to its host environment. 

source: https://www.spiceworks.com/it-security/data-security/articles/what-is-malware-analysis-definition-types-stages-best-practices/ 