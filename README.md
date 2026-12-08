
# 🚀 HireHeaven - AI-Powered Microservices Job Portal

A full-stack job portal built using a **Microservices Architecture** with AI-powered career assistance, asynchronous email notifications, and premium subscriptions.

HireHeaven connects recruiters and job seekers through a modern, scalable platform for job posting, application management, resume analysis, and career guidance.

## ✨ Features

### 🔐 Authentication
- Jobseeker and recruiter registration and login
- JWT-based authentication across services
- Forgot password and reset password functionality
- Role-based access control

### 🏢 Recruiter Dashboard
- Create and manage company profiles
- Upload company logos
- Post, manage and delete job listings
- View job applicants
- Shortlist or reject candidates
- Update application status

### 👨‍💼 Jobseeker Dashboard
- Create and manage personal profiles
- Add skills and upload resumes
- Browse and apply for jobs
- Track application status

### 🤖 AI-Powered Features
- **AI Career Guide:** Personalized career recommendations based on user skills.
- **AI Resume Analyser:** Resume analysis, feedback and improvement suggestions.
- Powered by Google Gemini API.

### 📧 Event-Driven Notifications
- Asynchronous email notifications using Apache Kafka
- Application status updates
- Password reset emails
- SMTP-based email delivery
- Non-blocking notification processing

### 💳 Premium Subscription
- Razorpay payment gateway integration
- Premium subscription management
- Secure payment processing in test mode

### ☁️ Cloud Storage
- Resume uploads using Cloudinary
- Company logo management
- Cloud-based media storage

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL, Neon |
| Authentication | JWT |
| Message Broker | Apache Kafka |
| Caching | Redis |
| Generative AI | Google Gemini API |
| Cloud Storage | Cloudinary |
| Payment Gateway | Razorpay |
| Containerization | Docker |
| Email Service | SMTP, Gmail |

## 🏗️ Microservices Architecture

The application consists of five independent backend services communicating through HTTP APIs and Apache Kafka.

| Service | Port | Responsibility |
|---|---|---|
| Frontend | 3000 | Next.js User Interface |
| Auth Service | 5000 | Authentication and Password Reset |
| Utility Service | 5001 | AI Tools, Uploads and Email Consumer |
| User Service | 5002 | User Profiles and Applications |
| Job Service | 5003 | Companies, Jobs and Applicants |
| Payment Service | 5004 | Payments and Subscriptions |

### Event-Driven Email Workflow

1. Auth or Job service publishes an event to Kafka.
2. Kafka processes the event asynchronously.
3. Utility service consumes the event.
4. SMTP delivers the email notification.

This architecture enables non-blocking email processing and separation of service responsibilities.

## 📁 Project Structure

```text
HireHeaven-Portal/
├── frontend/
├── services/
│   ├── auth/
│   ├── utils/
│   ├── user/
│   ├── job/
│   └── payment/
├── package.json
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vasubhatnagar567-cmd/HireHeaven-Portal.git

cd HireHeaven-Portal

npm install
```

### 2. Start Kafka and Redis

Make sure Docker Desktop is running.

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:4.1.0

docker run -d --name redis -p 6379:6379 redis
```

### 3. Install Dependencies

```bash
cd services/auth
npm install

cd ../utils
npm install

cd ../user
npm install

cd ../job
npm install

cd ../payment
npm install

cd ../../frontend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside each backend service.

| Service | Environment Variables |
|---|---|
| Auth | PORT, DB_URL, UPLOAD_SERVICE, JWT_SEC, Kafka_Broker, Frontend_Url, Redis_url |
| Utils | CLOUD_NAME, API_KEY, API_SECRET, API_KEY_GEMINI, SMTP_USER, SMTP_PASS |
| User | PORT, DB_URL, UPLOAD_SERVICE, JWT_SEC |
| Job | PORT, DB_URL, UPLOAD_SERVICE, JWT_SEC |
| Payment | PORT, Razorpay_Key, Razorpay_Secret, DB_URL, JWT_SEC |

Ensure that all services requiring authentication use the same JWT secret and database-dependent services use the same PostgreSQL database.

### 5. Run the Application

From the root directory:

```bash
npm run dev
```

Open the application:

http://localhost:3000

## 🔄 Application Workflow

```text
Register / Login
       ↓
Create Profile
       ↓
Post / Browse Jobs
       ↓
Submit Application
       ↓
Recruiter Reviews Application
       ↓
Application Status Updated
       ↓
Kafka Event Published
       ↓
Email Notification Delivered
```

## 📌 Key Technical Highlights

- Microservices-based backend architecture
- RESTful API development
- Event-driven communication using Apache Kafka
- Redis integration
- JWT-based authentication
- Generative AI integration using Google Gemini
- PostgreSQL database management
- Cloud-based file storage
- Payment gateway integration
- Docker-based infrastructure

## 🔮 Future Enhancements

- [ ] AI-powered job recommendations
- [ ] AI mock interview preparation
- [ ] Real-time chat between recruiters and candidates
- [ ] API Gateway integration
- [ ] Advanced recruiter analytics
- [ ] CI/CD pipeline
- [ ] Kubernetes deployment

## 🔒 Security

- Environment variables are excluded from version control.
- JWT-based authentication protects restricted endpoints.
- Sensitive API keys are stored on the backend.
- Razorpay integration operates in test mode.

## 👨‍💻 Maintainer

**GitHub:** [vasubhatnagar567-cmd](https://github.com/vasubhatnagar567-cmd)

## 🙏 Credits

Original project reference: [Akshay](https://github.com/akshayxcode2574/HireHeaven-Portal)

## ⭐ Support

If you find this project useful, consider giving the repository a star!
