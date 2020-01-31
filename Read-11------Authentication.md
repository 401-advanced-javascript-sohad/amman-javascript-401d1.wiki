# User Authentication and Authorization in modern Web Development

Generally speaking, the term authentication refers to any process of verification that someone, be it a human being or an automated system, is who (or what) it claims to be. This is also true within the context of the World Wide Web (WWW), where that same word is mostly used to denote any technique used by a website or service to collect a set of login info from a user agent, typically a web browser, and authenticate them using a membership and/or identity service.


Authentication should never be confused with Authorization, as it is a different process and is in charge of a very different task: to give a quick definition, we could say that the purpose of authorization is to confirm that the requesting user is allowed to have access to the action they want to perform. In other words, while authentication is about who he is, authorization is about what he’s allowed to do.


**To better understand the distance between these two apparently similar concepts, we could think of two real-world scenarios:**

* A free, yet registered account trying to gain access to a paid or premium only service or feature: this is a common example of authenticated, yet not authorized access; we know who he is, yet he’s not allowed to go there.
* An anonymous user trying to gain access to a publicly available page or file: this is an example of non-authenticated, yet authorized access; we don’t know who he is, yet he can access public resources just like everyone else.



**# How do you implement authentication in web application?**

* Create a Web Application Authentication Checklist. ...
* Update and Secure All Your Passwords. ...
* Store Sensitive Data Separate From Regular Data. ...
* Find and Analyze Your Web Application's Vulnerabilities. ...
* Test Your Web Application Authentication Based on the Lowest Permissions. ...
* Use a Web Application Firewal



**# Cryptography**
Cryptography is a method of protecting information and communications through the use of codes so that only those for whom the information is intended can read and process it. The pre-fix "crypt" means "hidden" or "vault" and the suffix "graphy" stands for "writing."


In computer science, cryptography refers to secure information and communication techniques derived from mathematical concepts and a set of rule-based calculations called algorithms to transform messages in ways that are hard to decipher. These deterministic algorithms are used for cryptographic key generation and digital signing and verification to protect data privacy, web browsing on the internet and confidential communications such as credit card transactions and email.



**# Hash Algorithms**
A hashing algorithm is a cryptographic hash function. It is a mathematical algorithm that maps data of arbitrary size to a hash of a fixed size. It’s designed to be a one-way function, infeasible to invert. However, in recent years several hashing algorithms have been compromised. This happened to MD5, for example — a widely known hash function designed to be a cryptographic hash function, which is now so easy to reverse — that we could only use for verifying data against unintentional corruption.

**# It’s easy to figure out what the ideal cryptographic hash function should be like:**

* It should be fast to compute the hash value for any kind of data;
* It should be impossible to regenerate a message from its hash value (brute force attack as the only option);
* It should avoid hash collisions, each message has its own hash;
* Every change to a message, even the smallest one, should change the hash value. It should be completely different. It’s called the avalanche effect


**# cipher algorithm :-**

In cryptography, a cipher (or cypher) is an algorithm for performing encryption or decryption—a series of well-defined steps that can be followed as a procedure. An alternative, less common term is encipherment. To encipher or encode is to convert information into cipher or code. In common parlance, "cipher" is synonymous with "code", as they are both a set of steps that encrypt a message; however, the concepts are distinct in cryptography, especially classical cryptography.

Codes generally substitute different length strings of character in the output, while ciphers generally substitute the same number of characters as are input. There are exceptions and some cipher systems may use slightly more, or fewer, characters when output versus the number that were input.

Codes operated by substituting according to a large codebook which linked a random string of characters or numbers to a word or phrase. For example, "UQJHSE" could be the code for "Proceed to the following coordinates." When using a cipher the original information is known as plaintext, and the encrypted form as ciphertext. The ciphertext message contains all the information of the plaintext message, but is not in a format readable by a human or computer without the proper mechanism to decrypt it.




**# The general HTTP authentication framework**
RFC 7235 defines the HTTP authentication framework which can be used by a server to challenge a client request and by a client to provide authentication information. The challenge and response flow works like this: The server responds to a client with a 401 (Unauthorized) response status and provides information on how to authorize with a WWW-Authenticate response header containing at least one challenge. A client that wants to authenticate itself with a server can then do so by including an Authorization request header field with the credentials. Usually a client will present a password prompt to the user and will then issue the request including the correct Authorization header.

![](https://docs.microsoft.com/en-us/aspnet/web-api/overview/security/basic-authentication/_static/image1.png)


**# Top 6 Secure Web Application Authentication Best Practices:-**

1. Create a web application authentication checklist.
2. Update and secure all your passwords. 
3. Store sensitive data separate from regular data.
4. Find and analyze your web application’s vulnerabilities. 
5. Test your web application authentication based on the lowest permissions.
6. Use a web application firewall. 


![modern web application ](https://stackify.com/wp-content/uploads/2017/05/web-application-architecture-example-diagram.png)