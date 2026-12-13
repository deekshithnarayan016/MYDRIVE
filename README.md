# ☁️ MyDrive – Cloud Storage Web Application

**MyDrive** is a cloud-based file storage and management web application inspired by Google Drive. It allows users to securely register, log in, upload files, organize folders, download files, and manage their stored data through a simple web interface.

The application uses **Python Flask** for backend development, **SQLite** for user account management, and **Microsoft Azure Blob Storage** for cloud-based file storage. It also includes email-based password recovery and automated deployment using GitHub Actions.

---
!! SINCE I TOOK A LIMITED AZURE SUBSCRIPTION THE APPLICATION IS NOT ACTIVE AT THIS TIME. HOPE YOU UNDERSTAND.

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Application Workflow](#-application-workflow)
- [Security Implementation](#-security-implementation)
- [Email Integration](#-email-integration)
- [Cloud Storage Integration](#-cloud-storage-integration)
- [Deployment and CI/CD](#-deployment-and-cicd)
- [Project Setup](#-project-setup)
- [Environment Variables](#-environment-variables)
- [Future Enhancements](#-future-enhancements)

---

## 🚀 Project Overview

MyDrive provides users with a centralized platform to store and manage files in the cloud.

Traditional local file storage restricts users to accessing files from a particular device. MyDrive addresses this limitation by integrating Azure Blob Storage, allowing files to be stored in cloud infrastructure rather than directly on the application server.

Each registered user gets an isolated storage location, ensuring that files belonging to one user are separated from those belonging to another.

The application combines user authentication, cloud storage operations, file management, and email-based account recovery into one platform.

---

## 🎯 Objectives

1. Develop a secure web-based cloud storage platform.
2. Implement user registration and authentication with password hashing.
3. Integrate Azure Blob Storage for cloud-based file management.
4. Provide file and folder operations such as upload, download, and deletion.
5. Implement email-based password recovery using Gmail SMTP.
6. Deploy the application on Microsoft Azure App Service.
7. Automate application deployment using GitHub Actions.

---

## ✨ Key Features

### 1. User Authentication

- New users can create accounts using their email address and password.
- Existing users can log in using registered credentials.
- Passwords are hashed before being stored in the database.
- Flask sessions maintain authenticated user access.
- Users can securely log out of their accounts.

### 2. Cloud File Upload

- Upload files directly through the web interface.
- Store uploaded files in Azure Blob Storage.
- Organize files using user-specific storage paths.
- Support folder-based organization through blob naming conventions.

### 3. File Management

Users can manage their uploaded files through the application.

Available operations include:

- Upload files.
- View stored files and folders.
- Download individual files.
- Delete individual files.
- Delete folders.
- Download folders as ZIP archives.

### 4. Email-Based Password Recovery

MyDrive includes a forgot-password feature that allows users to reset forgotten passwords.

The process works as follows:

1. The user enters their registered email address.
2. The Flask backend verifies whether the account exists.
3. A time-limited password reset token is generated.
4. A reset link is sent to the user's email using Gmail SMTP.
5. The user opens the link and enters a new password.
6. The backend validates the token and updates the password hash.

**Token expiration:** 30 minutes (1800 seconds).

### 5. Cloud Deployment

- Hosted using Microsoft Azure App Service.
- Files are stored using Azure Blob Storage.
- Application configuration is managed through environment variables.
- GitHub Actions is used for CI/CD automation.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| Cloud Storage | Azure Blob Storage |
| Cloud Hosting | Azure App Service |
| Authentication | Flask Sessions, Werkzeug |
| Password Hashing | PBKDF2 with SHA-256 |
| Email Service | Gmail SMTP |
| Email Library | Python smtplib |
| Reset Token Generation | itsdangerous |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Application Server | Gunicorn |

---

## 🏗️ System Architecture

MyDrive follows a simple client-server architecture with cloud storage integration.

```text
                 USER
                   |
                   |
             Web Browser
                   |
             HTML / CSS / JS
                   |
                   |
             FLASK BACKEND
                   |
          +--------+---------+
          |        |         |
          |        |         |
       SQLite   Azure      Gmail SMTP
       Database Blob       Email Service
                  Storage
          |        |
          |        |
       User     File Upload
       Details  Download
                Delete
                Management
```

### Component Responsibilities

**1. Frontend**
- Provides the user interface.
- Handles user interactions.
- Sends requests to Flask backend routes.
- Displays files and folders.

**2. Flask Backend**
- Handles authentication and session management.
- Processes file upload and download requests.
- Communicates with SQLite and Azure Blob Storage.
- Generates password-reset tokens.
- Sends password-reset emails.

**3. SQLite Database**
- Stores registered user email addresses.
- Stores securely hashed passwords.
- Handles user account information.

**4. Azure Blob Storage**
- Stores uploaded files in cloud storage.
- Organizes files using user-specific paths.
- Supports file upload, download, listing, and deletion.

**5. Gmail SMTP**
- Sends password-reset emails.
- Authenticates using a Gmail App Password.
- Uses an encrypted STARTTLS connection.

---

## 🔄 Application Workflow

### User Registration and Login

```text
User Registration
       |
       v
Enter Email and Password
       |
       v
Flask Backend
       |
       v
Generate Password Hash
       |
       v
Store Credentials in SQLite
       |
       v
User Login
       |
       v
Verify Password Hash
       |
       v
Create Flask Session
       |
       v
Access Dashboard
```

### File Upload Workflow

```text
User Selects File
       |
       v
Frontend Sends Request
       |
       v
Flask Upload Route
       |
       v
Verify User Session
       |
       v
Generate User-Specific Blob Path
       |
       v
Azure Blob Storage
       |
       v
File Stored Successfully
```

### Password Recovery Workflow

```text
User Clicks Forgot Password
       |
       v
Enter Registered Email
       |
       v
Flask Verifies Account
       |
       v
Generate Secure Reset Token
       |
       v
Create Reset Link
       |
       v
Gmail SMTP Sends Email
       |
       v
User Opens Reset Link
       |
       v
Validate Token
       |
       v
Update Password Hash
```

---

## 🔐 Security Implementation

Security is an important part of MyDrive.

### 1. Password Hashing

The application uses Werkzeug's password hashing utilities:

```python
from werkzeug.security import generate_password_hash, check_password_hash
```

- `generate_password_hash()` hashes passwords before storing them.
- `check_password_hash()` verifies passwords during login.
- PBKDF2 with SHA-256 is used as the password hashing method.
- Passwords are never stored as plain text.

### 2. Session Management

Flask sessions are used to maintain authenticated user access.

The application configures:

```python
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_SECURE = True
```

These settings help protect session cookies.

### 3. Secure Password Recovery

- Reset tokens are generated using `itsdangerous`.
- Tokens have a limited validity period of 30 minutes.
- Passwords are hashed again before updating the database.

### 4. Environment Variables

Sensitive configuration values, such as the Flask secret key, Azure Storage connection string, and Gmail credentials, are maintained through environment variables rather than being hardcoded in application source code.

---

## 📧 Email Integration

MyDrive uses Gmail SMTP to send password-reset emails.

**Configuration details:**

| Parameter | Configuration |
|---|---|
| SMTP Server | smtp.gmail.com |
| SMTP Port | 587 |
| Encryption | STARTTLS |
| Authentication | Gmail App Password |
| Python Library | smtplib |

### Implementation

The application connects to Gmail using:

```python
server = smtplib.SMTP("smtp.gmail.com", 587)

server.ehlo()
server.starttls()
server.ehlo()

server.login(
    os.getenv("EMAIL_ADDRESS"),
    os.getenv("EMAIL_PASSWORD")
)

server.send_message(msg)
server.quit()
```

A Gmail App Password is used instead of the regular Gmail account password.

---

## ☁️ Cloud Storage Integration

MyDrive uses Microsoft Azure Blob Storage to store user-uploaded files.

Instead of storing uploaded files directly on the application server, the application sends them to Azure Blob Storage.

### Storage Organization

Files are organized using user-specific paths.

Example:

```text
Azure Blob Storage
       |
       +---- users/
                |
                +---- user1@gmail.com/
                |         |
                |         +---- document.pdf
                |         +---- image.png
                |
                +---- user2@gmail.com/
                          |
                          +---- resume.pdf
                          +---- project.zip
```

This structure helps separate files belonging to different users.

### Storage Operations

The backend integrates with Azure Blob Storage through a separate `storage.py` module.

The storage functionality includes:

- `upload_file()` – Uploads files to Azure Blob Storage.
- `list_files()` – Retrieves stored files and folders.
- `get_download_url()` – Generates a URL for downloading a file.
- `delete_blob()` – Deletes stored blobs.

---

## 🚀 Deployment and CI/CD

The application is deployed using Microsoft Azure App Service.

### Deployment Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Automated Deployment
    |
    v
Azure App Service
    |
    v
Gunicorn
    |
    v
Flask Application
    |
    v
Azure Blob Storage
```

### Deployment Components

**GitHub**
- Stores the application source code.
- Maintains version history.
- Supports collaboration and code management.

**GitHub Actions**
- Automates the deployment workflow.
- Connects the repository with the deployment process.

**Azure App Service**
- Hosts the Flask web application.
- Runs the backend application using Gunicorn.

**Azure Blob Storage**
- Stores uploaded user files independently of the web application.

---

## 💻 Project Setup

Follow these steps to run MyDrive locally.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd MyDrive
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

If your repository contains a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

Otherwise, install the required packages:

```bash
pip install Flask Werkzeug azure-storage-blob itsdangerous gunicorn requests
```

### 5. Configure Environment Variables

Configure the environment variables described in the next section.

### 6. Run the Application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

---

## ⚙️ Environment Variables

The application requires environment variables for secure configuration.

| Variable | Description |
|---|---|
| `FLASK_SECRET_KEY` | Secret key used for Flask session signing and reset tokens |
| `AZURE_STORAGE_CONNECTION_STRING` | Azure Blob Storage connection string |
| `CONTAINER_NAME` | Azure Blob Storage container name |
| `EMAIL_ADDRESS` | Gmail address used to send reset emails |
| `EMAIL_PASSWORD` | Gmail App Password |

**Important:** Never upload actual credentials, connection strings, App Passwords, or secret keys to GitHub.

For local development, configure these variables in your terminal or a local `.env` file if your application is configured to load one.

For Azure deployment, configure them through the App Service environment settings.

---

## 🔮 Future Enhancements

The following features can be considered for future versions:

- Implement a 20 GB storage quota for each user.
- Add a storage usage indicator and progress bar.
- Implement file sharing through secure links.
- Add file previews for images and documents.
- Support drag-and-drop file uploads.
- Add file search and filtering.
- Implement user profile management.
- Add detailed storage analytics.
- Improve database scalability using Azure SQL or PostgreSQL.
- Introduce multi-factor authentication.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Developing full-stack web applications using Flask.
- Implementing authentication and password hashing.
- Integrating cloud storage using Azure Blob Storage.
- Working with relational databases using SQLite.
- Implementing email services using Gmail SMTP.
- Managing application secrets through environment variables.
- Deploying Python applications using Azure App Service.
- Automating deployment workflows using GitHub Actions.
- Understanding cloud application architecture and file management.

---

## 👨‍💻 Author

**Mudragiri Deekshith Narayan**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

---

## ⭐ Acknowledgement

MyDrive was developed as a hands-on project to explore cloud computing, backend development, secure authentication, cloud storage integration, and application deployment using Microsoft Azure.

If you find this project interesting, feel free to explore the repository!
