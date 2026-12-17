# RSA-Encryption-Decryption-Project
This is a simple project which illustrates how RSA encryption and decryption works over the internet

## Steps to follow:
1. Save the Receiver.py and Receiver_Key.py on receiver's machine.
2. Save the Sender.py on Sender's machine.
3. Write the IP address of sender's machine in the code at the line "sock.bind(('192.168.43.134',9999))" in place of "192.168.43.134" and also change the file path from the line "with open('d.jpg','rb') as file:"
4. Run the Sender.py file
5. Write the IP address of sender's machine in the code at the line "c_sock.bind(('192.168.43.134',9999))" in place of "192.168.43.134"
6. Run the Receiver.py

Now the files from sender will gets encrypted and than send to receiver and than receiver decrypts the file. Hence the file get transferred securely.


# 🔐 RSA File Encryption and Decryption Demo

## 📖 Overview
This Python project demonstrates the basic RSA public-key encryption process. It includes sender and receiver scripts, a receiver key-generation script, written RSA notes, and a sample image file. The example shows how a sender and receiver can exchange an encrypted file in a controlled learning setup.

> **Security warning:** This is an educational demonstration, not production-ready encryption software. Do not use it to protect private, valuable, or sensitive data. It does not provide the protections expected from modern, reviewed cryptographic software.

## 💡 Motivation
The project helps learners understand the main ideas behind public-key cryptography: public and private keys, modular arithmetic, encryption, and decryption.

## ✨ Features
- Demonstrates RSA key generation steps.
- Shows the relationship between the public key and private key.
- Includes sender and receiver Python scripts.
- Uses socket communication in the file-transfer example.
- Includes `RSA_Steps.txt` with the basic RSA mathematics.
- Includes `d.jpg` as a sample image file.

## 🧰 Tech Stack
- **Language:** Python
- **Networking:** Python `socket` module
- **Other modules:** Python standard library, including `random` and `math`
- **External packages:** None identified in the reviewed source files

## 🏗 Architecture
```mermaid
flowchart TD
    A[Receiver key setup] --> B[Public and private key values]
    B --> C[Sender script]
    D[Sample file] --> C
    C --> E[Encrypted data transfer]
    E --> F[Receiver script]
    B --> F
    F --> G[Decrypted output file]
```

## 🔬 Methodology
1. Choose prime numbers `p` and `q`.
2. Calculate `n = p × q` and the RSA totient.
3. Choose a public exponent that is valid for the totient.
4. Calculate the private exponent as a modular inverse.
5. Use the public key for the encryption demonstration and the private key for decryption.
6. The sender and receiver scripts demonstrate transferring the encrypted file data.

The code is a simplified learning example. Real RSA systems require carefully chosen key sizes, secure random number generation, safe padding, and a well-reviewed cryptographic library. This project should not be treated as a secure replacement for those systems.

## 📦 Installation
Install Python 3. The reviewed scripts use Python standard-library modules, so no third-party package installation was identified.

## ▶️ Execution
Review `RSA_Steps.txt`, `Receiver_Key.py`, `Receiver.py`, and `Sender.py` before running the example. The existing README describes a sender/receiver setup and requires the connection address and file path to match the test environment.

Run it only in a private, controlled lab using computers or virtual machines that you own or are authorised to test. Do not expose the demonstration service to the public internet or use it to transfer real private files.

## 📊 Results
A successful test should show that the receiver can recover the sample data sent by the sender. The repository does not include a formal security evaluation or performance benchmark. Correct file recovery in a demo does not prove that the encryption is secure.

## 🔮 Future Improvements
- Replace the custom RSA code with a recognised cryptography library for any real use.
- Use standardised RSA padding and secure key-generation settings.
- Add integrity protection and clear error handling.
- Add tests that compare the original and recovered sample file hashes.
- Document the key format, data format, and safe local test setup.
- Keep the current implementation clearly labelled as an educational example.
