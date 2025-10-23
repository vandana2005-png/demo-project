# Career Guidance Web Application

A comprehensive web application that provides personalized career guidance for students through interactive assessments, AI-powered recommendations, and educational tools.

## 🚀 Features

### Core Functionality
- **User Authentication**: Phone number-based OTP verification
- **Dual Dashboards**: Separate interfaces for school and college students
- **Interactive Assessments**: Question sets and games for skill evaluation
- **AI Chatbot**: Real-time career guidance and support
- **Personalized Recommendations**: Career paths, courses, colleges, and jobs
- **Admin Dashboard**: Complete management system for administrators

### Student Features
- **School Students**: Educational questions, learning games, subject recommendations
- **College Students**: Career assessments, skill games, course/job recommendations
- **Progress Tracking**: Monitor assessment completion and recommendations
- **Interactive Games**: 4-5 games designed to assess skills and interests

### Admin Features
- **User Management**: View, edit, and manage all users
- **Content Management**: Add/edit questions and games
- **Analytics Dashboard**: Monitor platform usage and performance
- **Recommendation Oversight**: Manage and review AI-generated suggestions

## 🛠 Technology Stack

### Backend
- **Node.js** with Express.js framework
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **Twilio** for OTP delivery
- **OpenAI API** for AI chatbot functionality
- **Socket.io** for real-time communication

### Frontend
- **React 18** with functional components and hooks
- **React Router** for navigation
- **Tailwind CSS** for styling
- **Axios** for API communication
- **React Hot Toast** for notifications
- **Framer Motion** for animations

### Security & Performance
- **Helmet.js** for security headers
- **Rate limiting** to prevent abuse
- **Input validation** with express-validator
- **CORS** configuration
- **Environment variables** for sensitive data

## 📋 Prerequisites

Before running the application, ensure you have:

- **Node.js** (v16 or higher)
- **MongoDB** (local or cloud instance)
- **Twilio Account** (for OTP functionality)
- **OpenAI API Key** (for AI chatbot)

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd career-guidance-app
```

### 2. Install Dependencies
```bash
# Install server dependencies
npm install

# Install client dependencies
cd client
npm install
cd ..
```

### 3. Environment Configuration
Create a `.env` file in the root directory:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/career-guidance

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-here

# Twilio Configuration (for OTP)
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_PHONE_NUMBER=your-twilio-phone-number

# OpenAI API (for AI chatbot)
OPENAI_API_KEY=your-openai-api-key

# Email Configuration (for notifications)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# Server Configuration
PORT=5000
NODE_ENV=development

# Admin Configuration
ADMIN_EMAIL=admin@careerguidance.com
ADMIN_PASSWORD=admin123
```

### 4. Database Setup
```bash
# Start MongoDB (if running locally)
mongod

# The application will automatically create the database and collections
```

### 5. Run the Application

#### Development Mode
```bash
# Start the server
npm run dev

# In another terminal, start the client
cd client
npm start
```

#### Production Mode
```bash
# Build the client
npm run build

# Start the server
npm start
```

## 📱 Usage Guide

### For Students

1. **Sign Up/Login**
   - Enter your phone number
   - Receive and verify OTP
   - Complete profile setup (school/college)

2. **Dashboard Navigation**
   - Access questions, games, chat, and recommendations
   - View progress and statistics

3. **Take Assessments**
   - Answer career-related questions
   - Play interactive games
   - Get personalized feedback

4. **AI Chatbot**
   - Ask career-related questions
   - Get instant guidance and support
   - Receive personalized advice

### For Administrators

1. **Admin Access**
   - Login with admin credentials
   - Access admin dashboard

2. **User Management**
   - View all users
   - Edit user profiles
   - Monitor user activity

3. **Content Management**
   - Add/edit questions
   - Create new games
   - Manage recommendations

4. **Analytics**
   - View platform statistics
   - Monitor user engagement
   - Track recommendation effectiveness

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/send-otp` - Send OTP to phone number
- `POST /api/auth/verify-otp` - Verify OTP and login
- `POST /api/auth/update-user-type` - Update user type

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `GET /api/users/recommendations` - Get user recommendations

### Questions
- `GET /api/questions` - Get questions for user type
- `POST /api/questions/submit` - Submit question answers

### Games
- `GET /api/games` - Get games for user type
- `GET /api/games/:id` - Get specific game
- `POST /api/games/:id/submit` - Submit game results

### Chat
- `POST /api/chat/message` - Send message to AI chatbot

### Admin
- `GET /api/admin/dashboard` - Get admin statistics
- `GET /api/admin/users` - Get all users
- `GET /api/admin/questions` - Get all questions
- `GET /api/admin/games` - Get all games
- `GET /api/admin/analytics` - Get analytics data

## 🚀 Deployment

### Using Heroku

1. **Prepare for Deployment**
```bash
# Install Heroku CLI
npm install -g heroku

# Login to Heroku
heroku login
```

2. **Create Heroku App**
```bash
heroku create your-app-name
```

3. **Set Environment Variables**
```bash
heroku config:set MONGODB_URI=your-mongodb-uri
heroku config:set JWT_SECRET=your-jwt-secret
heroku config:set TWILIO_ACCOUNT_SID=your-twilio-sid
heroku config:set TWILIO_AUTH_TOKEN=your-twilio-token
heroku config:set TWILIO_PHONE_NUMBER=your-twilio-number
heroku config:set OPENAI_API_KEY=your-openai-key
```

4. **Deploy**
```bash
git add .
git commit -m "Deploy to Heroku"
git push heroku main
```

### Using DigitalOcean

1. **Create Droplet**
   - Choose Ubuntu 20.04 LTS
   - Select appropriate size (2GB RAM minimum)

2. **Server Setup**
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install MongoDB
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org

# Install PM2
sudo npm install -g pm2
```

3. **Deploy Application**
```bash
# Clone repository
git clone <your-repo-url>
cd career-guidance-app

# Install dependencies
npm install
cd client && npm install && npm run build && cd ..

# Start with PM2
pm2 start server.js --name career-guidance
pm2 startup
pm2 save
```

### Using AWS

1. **EC2 Instance Setup**
   - Launch EC2 instance (t2.medium or larger)
   - Configure security groups (ports 22, 80, 443, 5000)

2. **Application Deployment**
```bash
# Install dependencies
sudo yum update -y
sudo yum install -y nodejs npm git

# Clone and setup
git clone <your-repo-url>
cd career-guidance-app
npm install
cd client && npm install && npm run build && cd ..

# Use PM2 for process management
sudo npm install -g pm2
pm2 start server.js --name career-guidance
```

## 🔒 Security Considerations

### Data Protection
- All user data is encrypted in transit (HTTPS)
- Sensitive information is hashed before storage
- Regular security updates and patches

### Authentication Security
- JWT tokens with expiration
- Rate limiting on authentication endpoints
- OTP verification with time limits

### API Security
- Input validation and sanitization
- CORS configuration
- Helmet.js security headers
- Rate limiting on all endpoints

## 📊 Monitoring & Maintenance

### Health Checks
- Database connection monitoring
- API endpoint health checks
- Error logging and tracking

### Performance Monitoring
- Response time tracking
- Memory usage monitoring
- Database query optimization

### Regular Maintenance
- Database cleanup and optimization
- Security updates
- Backup procedures
- Log rotation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation wiki

## 🔮 Future Enhancements

- **Machine Learning Integration**: Advanced recommendation algorithms
- **Video Assessments**: Video-based skill evaluations
- **Mobile App**: Native mobile applications
- **Advanced Analytics**: Detailed user behavior tracking
- **Integration APIs**: Third-party service integrations
- **Multi-language Support**: Internationalization
- **Advanced Admin Tools**: More sophisticated management features

---

**Built with ❤️ for student career guidance**
