# Equipment Management System - Full Stack Authentication & Database

A modern, full-stack equipment management application with enterprise-grade user authentication, SQL Server database integration, and complete audit logging.

## ✨ Features

### 🔐 **User Authentication**
- Secure login/register with JWT tokens
- Password hashing with bcryptjs
- Account lockout after failed attempts
- Session tracking and management
- Token validation on protected routes

### 💾 **Database Integrity**
- SQL Server with enforced constraints
- Foreign key relationships
- Check constraints for valid values
- Unique constraints on usernames/emails
- Audit logging for compliance

### 👥 **User Management**
- User search and filtering
- Department assignment (IT, HR, Sales, Projects, Quality, Stores)
- Last access time tracking
- User profile management
- Bulk user operations

### 📊 **Equipment Management**
- Equipment inventory tracking
- Serial number management
- Status monitoring (Available, In Use, Maintenance, Retired)
- Equipment assignment to users
- Condition tracking

### 📋 **Reporting & Audit**
- Complete audit trail of all actions
- Equipment summary reports
- User activity logs
- Change tracking (before/after values)
- Exportable reports

### 🎨 **Modern UI**
- Responsive design (mobile & desktop)
- Smooth animations and transitions
- Professional gradient styling
- Real-time form validation
- Login authentication UI

## 📁 Project Structure

```
├── server/                       # Backend (Node.js + Express)
│   ├── db/
│   │   ├── config.js            # SQL Server connection
│   │   └── schema.sql           # Database schema with constraints
│   ├── middleware/
│   │   └── auth.js              # JWT validation middleware
│   ├── routes/
│   │   ├── auth.js              # Authentication endpoints
│   │   └── users.js             # User management endpoints
│   └── server.js                # Main server file
│
├── src/                          # Frontend (React + Vite)
│   ├── components/
│   │   ├── UserCard.jsx         # User card component
│   │   ├── EquipmentItem.jsx    # Equipment checkbox component
│   │   └── LoginForm.jsx        # Login form component
│   ├── pages/
│   │   ├── UserSearch.jsx       # User search page
│   │   └── EquipmentManagement.jsx
│   ├── services/
│   │   └── api.js               # API client service
│   ├── context/
│   │   └── AppContext.jsx       # State management with backend
│   ├── styles/
│   │   ├── globals.css          # Global styling
│   │   └── auth.css             # Authentication styles
│   ├── App.jsx                  # Main app with routing
│   └── main.jsx                 # React entry point
│
├── .env                         # Environment configuration
├── .env.example                 # Example env file
├── package.json                 # Dependencies
├── vite.config.js              # Vite configuration
├── SETUP_GUIDE.md              # Detailed setup instructions
└── README.md                   # This file
```

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure SQL Server
Create `.env` file:
```env
DB_SERVER=localhost
DB_USER=sa
DB_PASSWORD=YourPassword123!
DB_NAME=EquipmentManagementDB
DB_PORT=1433
JWT_SECRET=change_this_to_random_string_in_production
PORT=5000
VITE_API_URL=http://localhost:5000/api
```

### 3. Initialize Database
- Open SQL Server Management Studio
- Connect to your server
- Execute `server/db/schema.sql`
- This creates all tables with integrity constraints

### 4. Start Application

**Option A: Both frontend and backend together**
```bash
npm run dev:all
```

**Option B: Separate terminals**
```bash
# Terminal 1 - Backend
npm run server

# Terminal 2 - Frontend  
npm run dev
```

Backend runs at: `http://localhost:5000`  
Frontend runs at: `http://localhost:5173`

---

## 🔐 Authentication

### Default Users
After running the schema, these users are created:
- **admin** - Default administrator
- **Thabo**, **Tim**, **Thando**, **Zethu**, **Chris**, **Lebo** - Standard users

Set passwords for these users during initial login or registration.

### Login Flow
1. Navigate to `/` (login page)
2. Enter username and password
3. JWT token stored in localStorage
4. Token automatically included in API requests
5. Token expires after 24 hours

### Protected Routes
All `/api/users` endpoints require valid JWT token in Authorization header:
```
Authorization: Bearer <your_token>
```

---

## 📊 Database Architecture

### Data Integrity Features
✅ **Foreign Keys** - Equipment references Users  
✅ **Check Constraints** - Valid departments, status values  
✅ **Unique Constraints** - Username, email must be unique  
✅ **Not Null** - Required fields enforced  
✅ **Indexes** - Performance optimization  
✅ **Stored Procedures** - Consistent business logic  

### Tables

**Users** - User accounts with authentication
- UserId, Username, Email, PasswordHash
- Department, IsActive, IsLocked
- FailedLoginAttempts, LastAccessTime
- CreatedAt, UpdatedAt, CreatedBy, UpdatedBy

**Equipment** - Equipment inventory
- EquipmentId, EquipmentName, SerialNumber
- Department, AssignedToUserId (FK)
- Status, Condition, PurchaseDate
- LastServiceDate, WarrantyExpiry, Notes

**Sessions** - Active user sessions
- SessionId, UserId (FK), Token
- IpAddress, UserAgent, LoginTime
- ExpiryTime, IsActive, LogoutTime

**AuditLog** - Compliance and change tracking
- AuditId, UserId (FK), ActionType
- TableName, RecordId, OldValues, NewValues
- ChangeReason, IPAddress, ActionDateTime

---

## 🔗 API Endpoints

### Authentication

#### POST `/api/auth/register`
Register new user
```json
{
  "username": "newuser",
  "email": "newuser@example.com",
  "password": "SecurePassword123!",
  "department": "IT"
}
```

#### POST `/api/auth/login`
Login user
```json
{
  "username": "Thabo",
  "password": "password"
}
```
Response includes JWT token

#### GET `/api/auth/verify`
Verify token validity
```
Authorization: Bearer <token>
```

#### POST `/api/auth/logout`
Logout user
```
Authorization: Bearer <token>
```

### User Management

#### GET `/api/users`
Get all active users
```
Authorization: Bearer <token>
```

#### GET `/api/users/:id`
Get user by ID
```
Authorization: Bearer <token>
```

#### PUT `/api/users/:id`
Update user department
```json
{
  "department": "Sales"
}
```

#### GET `/api/users/audit/log?limit=100`
Get audit log entries
```
Authorization: Bearer <token>
```

---

## 📱 Usage

## 📱 Usage

### Login Page
1. Enter your username and password
2. Click "Sign In"
3. On success, redirected to equipment management

### User Search Page
1. Browse all available users from database
2. Search by username (real-time filtering)
3. Filter by department (IT, HR, Sales, Projects, Quality, Stores)
4. Click user card to select for equipment assignment

### Equipment Management Page
1. Selected user displayed at top
2. Check equipment items as present
3. Enter monitor serial number if applicable
4. Save equipment data to database
5. View equipment summary report

---

## 🛠️ Development

### Project Scripts
- `npm run dev` - Start frontend dev server
- `npm run server` - Start backend server
- `npm run dev:all` - Start both (requires concurrently)
- `npm run build` - Build frontend for production
- `npm run preview` - Preview production build

### Adding New Features

**Adding API Endpoint:**
1. Create route in `server/routes/`
2. Add JWT middleware if protected
3. Log action to AuditLog
4. Update API service in `src/services/api.js`
5. Use in component via AppContext

**Adding Database Table:**
1. Add CREATE TABLE statement in `server/db/schema.sql`
2. Add foreign keys and constraints
3. Create stored procedures if needed
4. Restart server to initialize
5. Create corresponding API endpoints

---

## 🔒 Security

### Implemented
- ✅ Password hashing (bcryptjs - 10 rounds)
- ✅ JWT authentication (24-hour expiry)
- ✅ Account lockout (5 failed attempts)
- ✅ SQL injection prevention (parameterized queries)
- ✅ CORS validation
- ✅ Session tracking

### Recommendations for Production
1. Enable HTTPS/SSL
2. Change `JWT_SECRET` to strong random value
3. Add rate limiting middleware
4. Configure database backups
5. Use environment-specific configs
6. Implement request validation
7. Add logging/monitoring
8. Regular security audits

---

## 🐛 Troubleshooting

### "Cannot connect to server"
- Verify SQL Server is running
- Check credentials in `.env`
- Test connection: `sqlcmd -S localhost -U sa -P password`

### "Invalid object name 'Users'"
- Execute `server/db/schema.sql` in SQL Server
- Verify database was created

### "Login failed with 401"
- Verify username exists in database
- Check password is correct
- Account may be locked (5+ failed attempts)

### "CORS error" or "Cannot reach backend"
- Verify backend running: `curl http://localhost:5000/api/health`
- Check `VITE_API_URL` in frontend `.env`
- Ensure ports 5000 and 5173 are available

For more details, see [SETUP_GUIDE.md](./SETUP_GUIDE.md)

---

## 📚 Technologies

### Frontend
- **React 18.2** - UI framework
- **React Router 6.20** - Client-side routing
- **Vite 5.0** - Build tool and dev server
- **CSS3** - Modern styling with gradients

### Backend
- **Node.js** - JavaScript runtime
- **Express.js 4.18** - Web framework
- **JWT (jsonwebtoken)** - Authentication tokens
- **Bcryptjs** - Password hashing
- **MSSQL** - SQL Server driver

### Database
- **SQL Server 2019+** - Enterprise database
- **Stored Procedures** - Business logic
- **Indexes** - Query performance
- **Constraints** - Data integrity

### Development Tools
- **npm** - Package manager
- **concurrently** - Run multiple npm scripts
- **dotenv** - Environment variable management

---

## 📖 Documentation

- [SETUP_GUIDE.md](./SETUP_GUIDE.md) - Comprehensive setup instructions
- [SQL Server Docs](https://docs.microsoft.com/sql/)
- [Express.js Guide](https://expressjs.com/)
- [React Context API](https://react.dev/reference/react/useContext)
- [JWT.io](https://jwt.io/) - Token information

---

## 📝 Key Concepts

### Authentication Flow
1. User enters credentials on login page
2. Backend validates against Users table
3. Password verified using bcrypt comparison
4. JWT token generated and sent to frontend
5. Token stored in localStorage
6. Token included in all subsequent API requests
7. Backend validates token on protected routes

### Database Integrity
- **Foreign Keys** - Equipment must reference existing user
- **Check Constraints** - Department must be from valid list
- **Unique Constraints** - Username/Email cannot duplicate
- **Not Null** - Required fields enforced at database level
- **Defaults** - Timestamps auto-set on creation/update
- **Indexes** - Performance optimization on lookup fields

### State Management
AppContext provides:
- Authentication state (isAuthenticated, currentUser)
- User list from database
- Equipment data management
- API communication abstraction
- Error handling and loading states

---

## 🌐 Browser Support

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## 📧 Support & Contact

For issues or questions:
1. Review [SETUP_GUIDE.md](./SETUP_GUIDE.md)
2. Check [Troubleshooting](#-troubleshooting) section
3. Review server logs for errors
4. Test API endpoints manually with curl

---

**Version:** 1.0.0  
**Last Updated:** April 21, 2026  
**Status:** Production Ready
