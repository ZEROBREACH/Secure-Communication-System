# Secure-Communication-System-with-Encryption

# This project demonstrates how encryption and decryption can be used to secure digital communication between users.
# It highlights the importance of cryptography in protecting sensitive data from unauthorized access, interception, or leaks.

## Motivation: The Story Behind the Project

During the early stages of our project, my friend and I discussed a new idea through normal text messages and emails.
Unfortunately, some parts of our private conversation were leaked — most likely due to insecure communication channels.

That experience taught us a valuable lesson:

“Even the best idea isn’t safe without protection.”

To prevent such incidents in the future, we decided to use encryption and decryption for all our communications.
This inspired us to build this project on Kali Linux, showcasing how cryptographic methods can be applied to real-life scenarios.

# Step By Step Guide On Asymmetric & AES Encryption On Kali Linux
step 1: Generate an RSA Pair Key

```
openssl genpkey -algorthm RSA out private_key.pem -aes256
```
<img width="1883" height="215" alt="image" src="https://github.com/user-attachments/assets/d528085b-154a-4c0d-b410-d065451b8cc0" />

<img width="1891" height="235" alt="image" src="https://github.com/user-attachments/assets/a8a7febb-11bc-483a-b70d-b71562eb31fc" />

**Private Key**
<img width="586" height="526" alt="image" src="https://github.com/user-attachments/assets/79ddc4a6-d269-474f-b131-c59af048c327" />

You will be prompted to set a passphrase for extra security

# Step 2: Extract The Public Key
```
openssl rsa -in private_key.pem -pubout -out public_key.pem
```
<img width="497" height="15" alt="image" src="https://github.com/user-attachments/assets/5f98028a-8795-429b-8163-049b11ca7215" />

Now you have 
*private_key.pem
*public_key.pem

# Step 3: encrypt a file using the public key 
```
openssl pkeyutl -encrypt -pubin  -inkey public_key.pem -in secret.txt -out secret.enc
```
<img width="706" height="18" alt="image" src="https://github.com/user-attachments/assets/2548c8ec-ca22-4cf0-8dea-2989bf310f06" />
<img width="1796" height="121" alt="image" src="https://github.com/user-attachments/assets/3efa1acc-b796-4d32-8eb5-4e6f7134d54e" />

The file secret.txt is now encrypted as secret.enc

# step 4|: decrypt the file using the private key
```
openssl pkeyutl -decrypt -inkey private_key.pem -in secret.enc -out secret.txt
```
<img width="716" height="132" alt="image" src="https://github.com/user-attachments/assets/016bf6f8-a524-4f4d-a8c3-2108fc88a672" />






