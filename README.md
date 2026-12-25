# String Encryption and Decryption Portal

A Python and Tkinter desktop demo for encrypting and decrypting text, with recipient selection, validation, and an animated lock interface.

> [!WARNING]
> Educational demo only. The source contains hard-coded keys and credentials, and the AES authentication tag is not stored or verified. Do not use this project to protect real secrets or sensitive data.

## Quick start

Requires Python 3 with Tkinter, plus Pillow and PyCryptodome. On Linux, install your distribution's Tkinter package if it is not already available.

```sh
git clone https://github.com/shivanand-satao/encryption-and-decryption-of-files.git
cd encryption-and-decryption-of-files
python -m pip install pillow pycryptodome
python interface.py
```

Run from the repository root so the app can load `encrypt.gif`. Use `python3` instead of `python` on systems where that is the Python 3 command; a virtual environment is recommended.

## Using the demo

Enter the demo password `1234567890` in the main window. It is hard-coded in `interface.py` and is not a secret.

**Encrypt:** Click ENCRYPT, enter text in the pop-up and click Next. Select a recipient and click Submit. Copy the entire resulting string.

**Decrypt:** Paste the complete string into the main decryption text box, enter the same password and click DECRYPT. In the validation pop-up, enter the selected recipient's `masked_name` and `birth_date` from the `recipients` dictionary in `interface.py`, then click Validate.

For example, select `sharvari` and validate with masked name `shar` and birth date `1111`. Use the values as stored in the source; the pop-up labels the date as DD-MM, but the sample values have no hyphen.

The output contains colon-separated ciphertext, nonce and shifted recipient fields. The shift is lossy and can produce control characters or colons, which can make copying or parsing fail for some values.

## Repository layout

`interface.py` contains the GUI and demo logic; `encrypt.gif` is the lock animation; `README.md` is this guide.

## Troubleshooting

If `PIL` or `Crypto` cannot be imported, install the dependencies with the same Python interpreter used to run the app. If `encrypt.gif` is not found, run from the repository root. Tkinter also needs a graphical desktop session.

## 📸 Screenshots

### 1. Main Interface
![Screenshot 2024-12-21 175528](https://github.com/user-attachments/assets/d87213ae-3a42-43ff-be53-2b5dbfd61ae7)
*The main application window showing encryption (left) and decryption (right) panels with the central lock icon.*


### 2. Encryption Process
![Encryption Process]![Screenshot 2024-12-21 175603](https://github.com/user-attachments/assets/df2e7d90-0bfe-4093-8201-4370d246cad2)
*Text encryption interface with recipient selection dropdown.*

### 3. Recipient Selection
![Reciepient Selection]![Screenshot 2024-12-21 175648](https://github.com/user-attachments/assets/22589be9-40e2-4398-b589-5dbf5fb0851d)
*Selecting a recipient for message encryption with predefined user list.*

### 4. Decryption Validation
![Decryption Validation]![Screenshot 2024-12-21 175654](https://github.com/user-attachments/assets/455b5d02-1e46-4d3d-a6e9-4a7048478fc6)

*Recipient validation pop-up for decryption.*

