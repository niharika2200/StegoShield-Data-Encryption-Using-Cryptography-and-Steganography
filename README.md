# 🛡️ StegoShield – Secure Data Encryption Using Cryptography and Steganography

**StegoShield** is a Python-based security project that combines Cryptography and Steganography to protect confidential information.

It encrypts secret messages using **AES-256-GCM encryption** and hides the encrypted data inside PNG images using **LSB (Least Significant Bit) Steganography**.

The main objective is to provide two layers of security:
- **Cryptography:** Protects the actual message by converting it into unreadable encrypted data.
- **Steganography:** Hides the existence of the encrypted message inside an image.

## ✨ Features

- 🔐 **Message Encryption:** Encrypt secret messages using AES-256-GCM.
- 🖼️ **Image-Based Data Hiding:** Hide encrypted messages inside PNG images using LSB steganography.
- 🔓 **Message Extraction:** Extract hidden encrypted data from stego images.
- 🔑 **Password-Based Decryption:** Decrypt messages using the correct password.
- 📋 **Activity Logs:** Maintain records of encryption and decryption operations using MySQL.
- 🌐 **User-Friendly Interface:** Simple web interface developed using Streamlit.
- 🛡️ **Secure Key Derivation:** Generate encryption keys using PBKDF2-HMAC-SHA256.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Pillow (PIL) | Image processing |
| Cryptography | Encryption and decryption |
| AES-256-GCM | Secure message encryption |
| LSB Steganography | Hiding data inside images |
| MySQL | Storing activity logs |
| SQL | Database management |
| Git & GitHub | Version control and project hosting |

## ⚙️ How It Works

The project follows these steps:

1. User uploads a PNG image.
2. User enters a secret message and password.
3. The application generates a random salt and nonce.
4. PBKDF2-HMAC-SHA256 derives a 256-bit encryption key from the password.
5. AES-256-GCM encrypts the secret message.
6. LSB Steganography hides the encrypted data inside the image pixels.
7. The application generates a new PNG image containing the hidden message.
8. The receiver uploads the stego image and enters the correct password.
9. The application extracts and decrypts the hidden message.
10. Activity details can be stored in the MySQL database.

## 📂 Project Structure

```text
StegoShield/
│
├── app.py
├── crypto_utils.py
├── stego_utils.py
├── database.py
├── schema.sql
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
│
└── tests/
    └── test_stegoshield.py
```

## 💻 Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.10 or above
- Visual Studio Code (recommended)
- MySQL Server (optional, for activity logs)
- Git (for GitHub)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/StegoShield.git
```

### Step 2: Open the Project Folder

```bash
cd StegoShield
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
python -m streamlit run app.py
```

Open your browser at:

```text
http://localhost:8501
```

## 🗄️ MySQL Database Setup (Optional)

MySQL is used to maintain activity logs.

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Execute the SQL commands available in `schema.sql`.
4. Copy `.env.example` to `.env`.
5. Enter your MySQL credentials in `.env`.
6. Restart the application.

Never upload your `.env` file or database passwords to GitHub.

## 🚀 Application Modules

| Module | Description |
|---|---|
| `app.py` | Main Streamlit application |
| `crypto_utils.py` | Message encryption and decryption |
| `stego_utils.py` | Hiding and extracting encrypted data |
| `database.py` | MySQL connection and activity logging |
| `schema.sql` | Database and table creation |
| `tests/` | Basic automated project tests |

## 🧪 Testing

Run the following command to execute the included tests:

```bash
python -m unittest discover -s tests -v
```

The tests cover:

- Encryption and decryption.
- Incorrect password handling.
- Hiding and extracting messages.
- Detection of images without hidden data.

## 🖼️ Image Requirements

- Supported image format: PNG.
- RGB images are supported.
- Larger images provide more storage capacity.
- Avoid resizing, cropping, editing or recompressing stego images.
- JPEG images are not supported by the current application.

**Recommendation:** Use PNG images with dimensions of 1000 × 1000 pixels or larger for initial testing.

## 🔒 Security Concepts Used

- Confidentiality
- Cryptography
- AES-256-GCM authenticated encryption
- Password-based key derivation
- Random salt and nonce generation
- Least Significant Bit (LSB) steganography
- Image processing
- Secure database operations

## ⚠️ Limitations

- Hidden data may be destroyed if the image is resized or compressed.
- JPEG format is unsuitable for preserving the embedded LSB data.
- The wrong password will prevent successful decryption.
- LSB steganography does not guarantee undetectability.
- This project is an educational prototype and has not undergone a professional security audit.

## 🎯 Project Objective

The objective of StegoShield is to demonstrate how cryptography and steganography can work together to improve data confidentiality and provide an additional layer of information protection.

## 🔮 Future Enhancements

- User authentication and registration.
- Support for multiple image formats with appropriate embedding techniques.
- Advanced steganography algorithms.
- Improved activity monitoring dashboard.
- Secure file encryption and hiding.
- Cloud-based deployment.

## 👩‍💻 Author

**Niharika**

Project: StegoShield – Data Encryption Using Cryptography and Steganography

## 📜 License

This project is developed for educational and academic purposes.
