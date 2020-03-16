### Providing Security for User password stored in Database
1. Encryption Algorithm
2. Hashing Algorithm
### Encryption Algorithm:
Encryption is the process of encoding simple text and other information that can be accessed by the sole authorized entity if it has a decryption key.

![image](https://user-images.githubusercontent.com/56631969/76750014-82cca000-67a3-11ea-8e42-9c0143af2058.png)

### Hashing Algorithm:
In hashing, data is converted to the hash using some hashing function, which can be any number generated from string or text. Various hashing algorithms are MD5, SHA256. Data once hashed is non-reversible.

![image](https://user-images.githubusercontent.com/56631969/76750546-844a9800-67a4-11ea-8df9-90aecce67807.png)

### Advantage/Disadvantages of Hashing over Encryption:

1. Encrypting the Passwords:
In General, comparing to plain text, encrypting the password is better option. But however, someone will always have the ability to decrypt the passwords. This is because in order for the web server to authenticate the passwords, it must be able to decrypt the passwords which means that the decryption key must be stored somewhere the server can access. The main disadvantage of this is that Consequently, anyone with access to the server will be able to decrypt the passwords as well. 

2. Hashing the Passwords: 
This is typically the best method since even if the server is compromised, the passwords are still protected (within reason). The main disadvantage of this is that it is not possible to recover a password; you can only reset your password.

### What you mean by Hashing?
Hashing is the practice of using an algorithm to map data of any size to a fixed length. This is called a hash value (or sometimes hash code or hash sums)

### What you mean by SALT?
SALTED SECURE HASH ALGORITHM (SALT): Salted secured hash algorithm helps protect password hashes against dictionary attacks by introducing additional randomness. Password hash salting is when random data – a salt – is used as an additional input to a hash function that hashes a password. The goal of salting is to defend against dictionary attacks or attacks against hashed passwords using a rainbow table.

To salt a password hash, a new salt is randomly generated for each password. The salt and the password are concatenated and then processed with a cryptographic hash function. The resulting output (but not the original password) is stored with the salt in a database.

### Types of Hashing the passwords with SALT:
### Type – 1: Hashing Algorithm with fixed salt

![image](https://user-images.githubusercontent.com/56631969/76753735-06d45700-67a7-11ea-9757-a77cce381488.png)

### Type – 2: Hashing Algorithm with Random salt

![image](https://user-images.githubusercontent.com/56631969/76753522-cf65aa80-67a6-11ea-9f2f-6ff9c68c7602.png)

### Detail Explanation of Hashing Algorithm using SALT:

In general, hashed password is not much secured, so that we will be using SALT, which is nothing but random string, we will be prepending or appending with our password, by that additional layer of security will be added to password.
Initially user during sign up page we will be getting user password and then runtime we will generate random string known as salt, by the time we will concatenate salt with user password and generate Hash password via SHA-1 algorithm and store in dB, When the user login to the website subsequently, the password hash entered by the user is matched against the password hash stored in the DB, then we will allow user to login our page.



