## Explain a Sniffing attack using non-technical terms.
A sniffing attack is like eavesdropping on conversations in a crowded café, but instead of people talking, it's computers sending information across a network. It involves secretly listening in on this data, potentially capturing sensitive information like passwords, without anyone knowing. It's akin to snooping and overhearing things that shouldn't be heard.
## What are the two types of sniffing attacks and what are some pros and cons of each approach?
Passive Sniffing:

Pros:
It's less likely to be detected because it doesn't involve actively sending any data onto the network.
It's relatively easier to execute since the attacker simply listens to the data passing through the network.
Cons:
It's limited to capturing unencrypted data, as encrypted data would be gibberish without the decryption key.
It might require a longer period of monitoring to capture useful information.
Active Sniffing:

Pros:
It can capture both encrypted and unencrypted data since the attacker can manipulate the network to decrypt encrypted traffic.
It can be more targeted and efficient in capturing specific types of data.
Cons:
It's riskier as it involves actively injecting packets into the network, which increases the chance of detection.
It often requires more sophisticated tools and techniques, making it more complex to execute.
## How does encryption protect traffic against sniffing attacks?
Encryption scrambles data, rendering it unreadable without the decryption key. This protects against sniffing attacks by ensuring intercepted data remains incomprehensible to unauthorized parties. Without the key, even if intercepted, the data remains secure and inaccessible.

source: https://chat.openai.com/c/2742db96-9e6a-4dbf-b293-eba92c7c9aa7