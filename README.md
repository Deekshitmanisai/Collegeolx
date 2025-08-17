# CollegeOLX - College Marketplace Platform

A full-stack web application that serves as a marketplace platform specifically designed for college students to buy and sell items within their campus community.

## 🎯 Project Overview

CollegeOLX is essentially a "Craigslist for college students" with admin moderation capabilities. It provides a secure, user-friendly platform where students can list items for sale, browse available products, and manage their marketplace activities.

## 🏗️ Architecture

This is a **full-stack application** with:

- **Backend**: Java/Spring Boot (Server-side)
- **Frontend**: React/JavaScript (Client-side)
- **Database**: MongoDB (NoSQL database)

## 🚀 Features

### User Management
- **User Registration**: Students can register with email, name, and password
- **Admin Registration**: Special admin registration with code "ADMIN123"
- **Role-based Access**: Two user roles - STUDENT and ADMIN
- **Authentication**: Secure login/logout functionality

### Product Management
- **Product Listing**: Users can list items for sale with title, description, price, and category
- **Product Status**: Products have approval workflow (PENDING → APPROVED/REJECTED)
- **Product Discovery**: Browse available/approved products
- **Seller Information**: Products are linked to seller accounts

### Admin Features
- **Dashboard**: Overview of system statistics (users, products, transactions)
- **Product Moderation**: Approve or reject pending products
- **User Management**: View and manage user accounts
- **Product Management**: Full control over product listings

### User Features
- **Buy Products**: Browse and purchase items
- **Sell Products**: Create new product listings
- **Favorites**: Save favorite products
- **Dashboard**: Personal dashboard for managing listings

## 🛠️ Technology Stack

### Backend
- **Java 21** (Latest LTS version)
- **Spring Boot 3.1.5** framework
- **Spring Security** for authentication and authorization
- **Spring Data MongoDB** for database operations
- **Maven** build tool
- **Lombok** for reducing boilerplate code

### Frontend
- **React 18.2.0**
- **Material-UI (MUI) v5** for UI components
- **React Router DOM v6** for routing
- **Axios** for HTTP requests
- **Formik** with Yup validation
- **Framer Motion** for animations

### Database
- **MongoDB Atlas** (Cloud-hosted NoSQL database)

## 📁 Project Structure

```
Collegeolx-main/
├── collegeolx/                    # Java Backend
│   ├── src/main/java/com/collegeolx/collegeolx/
│   │   ├── CollegeolxApplication.java
│   │   ├── config/                # Configuration files
│   │   ├── controller/            # REST API endpoints
│   │   ├── model/                 # Data models
│   │   ├── repository/            # Data access layer
│   │   └── service/               # Business logic
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
├── frontend/                      # React Frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── admin/            # Admin components
│   │   │   ├── auth/             # Authentication components
│   │   │   ├── layout/           # Layout components
│   │   │   ├── pages/            # Page components
│   │   │   └── products/         # Product components
│   │   ├── context/              # React context
│   │   ├── services/             # API services
│   │   └── styles/               # Styling
│   └── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- **Java 21** or higher
- **Node.js** (for React frontend)
- **MongoDB Atlas** account (or local MongoDB)

### Installation

#### 1. Clone the Repository
```bash
git clone <repository-url>
cd Collegeolx-main
```

#### 2. Backend Setup
```bash
cd collegeolx
./mvnw clean install
./mvnw spring-boot:run
```

The backend will start on `http://localhost:8085`

#### 3. Frontend Setup
```bash
cd frontend
npm install
npm start
```

The frontend will start on `http://localhost:3000`

### Database Configuration

Update the MongoDB connection string in `collegeolx/src/main/resources/application.properties`:

```properties
spring.data.mongodb.uri=your_mongodb_connection_string
spring.data.mongodb.database=collegeolx
server.port=8085
```

## 🔐 Admin Access

To register as an admin:
1. Use the registration form
2. Set role as "ADMIN"
3. Enter admin code: **ADMIN123**

## 📊 Database Schema

### User Collection
```json
{
  "id": "MongoDB ObjectId",
  "name": "String",
  "email": "String",
  "password": "String",
  "role": "STUDENT|ADMIN",
  "adminCode": "String"
}
```

### Product Collection
```json
{
  "id": "MongoDB ObjectId",
  "title": "String",
  "description": "String",
  "price": "BigDecimal",
  "sellerId": "String",
  "category": "String",
  "status": "PENDING|APPROVED|REJECTED",
  "createdAt": "Date"
}
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Products
- `GET /api/products` - Get all products
- `GET /api/products/available` - Get approved products
- `GET /api/products/status/{status}` - Get products by status
- `POST /api/products` - Create new product

### Admin
- `GET /api/admin/stats` - Get system statistics
- `GET /api/admin/products/pending` - Get pending products
- `POST /api/admin/products/{id}/approve` - Approve product
- `POST /api/admin/products/{id}/reject` - Reject product

## 🎨 Features in Detail

### User Interface
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Material Design**: Modern UI using Material-UI components
- **Dark/Light Theme**: Toggle between themes
- **Smooth Animations**: Enhanced UX with Framer Motion

### Security Features
- **Password Protection**: Secure user authentication
- **Role-based Access**: Different permissions for students and admins
- **CORS Configuration**: Secure cross-origin requests
- **Input Validation**: Server-side and client-side validation

### Admin Panel
- **Dashboard Analytics**: Real-time statistics
- **Product Moderation**: Approve/reject listings
- **User Management**: View and manage user accounts
- **System Monitoring**: Track platform usage

## 🐛 Troubleshooting

### Common Issues

1. **Port Already in Use**
   - Backend: Change port in `application.properties`
   - Frontend: Use `npm start -- --port 3001`

2. **MongoDB Connection Issues**
   - Verify connection string in `application.properties`
   - Check network connectivity
   - Ensure MongoDB Atlas IP whitelist includes your IP

3. **Node.js Version Issues**
   - Use Node.js version 16 or higher
   - Clear npm cache: `npm cache clean --force`

4. **Java Version Issues**
   - Ensure Java 21 is installed
   - Set JAVA_HOME environment variable

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 👥 Authors

- **CollegeOLX Team**

## 🙏 Acknowledgments

- Spring Boot community
- React and Material-UI teams
- MongoDB Atlas for database hosting

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team

---

**CollegeOLX** - Making campus commerce simple and secure! 🎓🛒
