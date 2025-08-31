# Priests Community ERP - Desktop Application

A modern, offline-first desktop ERP application built specifically for managing priests' communities. Features comprehensive financial management, member tracking, and multilingual support (English & French).

## ✨ Features

### 📊 **Dashboard**
- Real-time financial overview (income, expenses, balance)
- Interactive charts (Pie charts for category breakdown, Bar charts for comparisons)
- Monthly/yearly filtering and analytics
- Visual summary cards with key metrics

### 👥 **Members Management**
- Complete member profiles (name, arrival date, role/function, contributions)
- Role-based categorization (Priest, Deacon, Brother, Novice, etc.)
- Monthly contribution tracking
- Search and filter capabilities

### 💸 **Expenses Tracking**
- Normalized category system (Food, Workers, State, Spiritual Life, etc.)
- Detailed subcategories for precise tracking
- Member expense assignments (who paid for what)
- Date-based organization and notes

### 💰 **Income Management**
- Multiple income sources (Salaries, Collections, Mass Intentions, Donations, etc.)
- Category-based organization
- Comprehensive notes and tracking

### 📈 **Budget Planning**
- Monthly budget vs actual comparison
- Category-wise budget allocation
- Visual progress tracking
- Variance analysis

### 🌍 **Internationalization (i18n)**
- Full English and French language support
- Easy language switching
- Extensible for additional languages
- Localized date and currency formatting

### 🔐 **Security**
- Password-protected access
- Role-based permissions (Admin, Treasurer, Member)
- Secure database with encrypted passwords
- Local data storage for privacy

### 📱 **Modern UI/UX**
- Clean, responsive design with TailwindCSS
- Dark/light theme support (coming soon)
- Intuitive navigation and user experience
- Modern iconography with Heroicons

## 🛠️ Technical Architecture

### **Frontend**
- **React 19** with TypeScript for type safety
- **TailwindCSS** for modern styling
- **Chart.js & react-chartjs-2** for interactive charts
- **React Router** for navigation
- **React i18next** for internationalization

### **Backend**
- **Electron** for cross-platform desktop app
- **SQLite** for local database storage
- **Node.js** with TypeScript
- **bcryptjs** for password encryption

### **Database Schema**
```sql
-- Users (authentication)
users (id, username, password_hash, role, created_at)

-- Members management
members (id, first_name, last_name, arrival_date, role_function, monthly_contribution, active)

-- Normalized categories system
categories (id, name, name_en, name_fr, type, active)
subcategories (id, category_id, name, name_en, name_fr, active)

-- Financial transactions
expenses (id, date, subcategory_id, amount, paid_by_member_id, notes)
income (id, date, category_id, amount, notes)

-- Optional features
contributions_history (id, member_id, month, expected_amount, paid_amount)
budget (id, month, category_id, planned_amount, actual_amount)
```

## 🚀 Installation & Setup

### **Prerequisites**
- Node.js 18+ 
- npm or yarn
- SQLite (automatically included)

### **1. Clone the Repository**
```bash
git clone <repository-url>
cd priests-community-erp
```

### **2. Install Dependencies**
```bash
# Install main dependencies
npm install

# Install frontend dependencies
cd frontend
npm install
cd ..
```

### **3. Build the Application**
```bash
# Build Electron main process
npm run build:main

# Build React frontend (for production)
npm run build:renderer
```

### **4. Run in Development Mode**
```bash
# Start React development server (in one terminal)
cd frontend
npm start

# Start Electron app (in another terminal)
npm run electron:dev
```

### **5. Build for Production**
```bash
# Build everything
npm run build

# Create distributable packages
npm run dist
```

## 🎯 Default Credentials

**Username:** `admin`  
**Password:** `admin123`

*⚠️ Change these credentials immediately after first login!*

## 📁 Project Structure

```
priests-community-erp/
├── main/                          # Electron main process
│   ├── main.ts                   # Main Electron file
│   ├── database.ts               # Database initialization
│   └── preload.ts                # IPC bridge
├── frontend/                     # React frontend
│   ├── src/
│   │   ├── components/           # React components
│   │   │   ├── Dashboard/        # Dashboard components
│   │   │   ├── Members/          # Member management
│   │   │   ├── Expenses/         # Expense tracking
│   │   │   ├── Income/           # Income management
│   │   │   ├── Budget/           # Budget planning
│   │   │   ├── Layout/           # Navigation & layout
│   │   │   └── Auth/             # Authentication
│   │   ├── contexts/             # React contexts
│   │   │   ├── AuthContext.tsx   # Authentication state
│   │   │   └── DataContext.tsx   # Data management
│   │   ├── i18n/                 # Internationalization
│   │   │   ├── locales/          # Language files
│   │   │   └── index.ts          # i18n configuration
│   │   └── types/                # TypeScript definitions
│   ├── public/                   # Static assets
│   └── package.json              # Frontend dependencies
├── dist/                         # Built application files
├── package.json                  # Main package configuration
└── README.md                     # This file
```

## 🔧 Available Scripts

### **Development**
- `npm run start` - Build main process and start Electron
- `npm run electron:dev` - Start Electron in development mode
- `npm run build:main` - Build Electron main process
- `npm run build:renderer` - Build React frontend

### **Production**
- `npm run build` - Build everything for production
- `npm run pack` - Package the application
- `npm run dist` - Create distribution files

### **Frontend Only**
```bash
cd frontend
npm start        # Start React development server
npm run build    # Build React for production
npm test         # Run tests
```

## 🌟 Usage Guide

### **Getting Started**
1. Launch the application
2. Login with default credentials (admin/admin123)
3. Create your first member in the Members section
4. Set up categories and subcategories for expenses
5. Start tracking income and expenses
6. Monitor your community's financial health on the Dashboard

### **Adding Members**
1. Navigate to Members section
2. Click "Add Member" button
3. Fill in member details (name, role, contribution amount)
4. Save the member profile

### **Tracking Expenses**
1. Go to Expenses section
2. Click "Add Expense" 
3. Select category and subcategory
4. Enter amount and notes
5. Optionally assign to a member who paid

### **Recording Income**
1. Navigate to Income section
2. Click "Add Income"
3. Select income source category
4. Enter amount and any notes
5. Save the transaction

### **Language Settings**
- Click the language toggle in the header (EN/FR)
- Application automatically switches languages
- All data labels are translated

## 📊 Default Categories

### **Expense Categories**
- **Alimentation** (Food): Potatoes, Sugar, Meat, Vegetables, Fruits, Cereals
- **Ouvriers** (Workers): Labor costs and services
- **État** (State): Government-related expenses
- **Vie spirituelle** (Spiritual Life): Religious activities
- **Locomotion** (Transportation): Travel and vehicle expenses
- **Besoins des frères** (Brothers' Needs): Personal needs
- **Autres** (Others): Miscellaneous expenses

### **Income Categories**
- **Salaire de frères** (Brothers' Salary)
- **Quêtes** (Collections)
- **Intentions de messes** (Mass Intentions)
- **Dons** (Gifts)
- **Donations** (Donations)
- **Apostolats** (Apostolates)
- **Autres** (Others)

## 🔐 Security Features

- **Password Encryption**: All passwords are hashed with bcrypt
- **Local Database**: SQLite database stored locally for privacy
- **Role-based Access**: Different permission levels (Admin, Treasurer, Member)
- **Session Management**: Secure authentication state management

## 🌍 Internationalization

The application supports:
- **English** (en)
- **French** (fr)
- Easy extensibility for additional languages

To add a new language:
1. Create a new JSON file in `frontend/src/i18n/locales/`
2. Add translations for all keys
3. Update the language configuration in `frontend/src/i18n/index.ts`

## 📈 Charts and Analytics

The Dashboard provides:
- **Pie Charts**: Expense and income distribution by category
- **Bar Charts**: Budget vs actual comparisons
- **Summary Cards**: Key financial metrics
- **Time Filtering**: Monthly, yearly, and custom date ranges

## 🚨 Troubleshooting

### **Common Issues**

1. **Database Connection Error**
   - Ensure the app has write permissions in the user data directory
   - Check if SQLite is properly installed

2. **React Development Server Not Starting**
   - Clear npm cache: `npm cache clean --force`
   - Delete node_modules and reinstall: `rm -rf node_modules && npm install`

3. **Tailwind CSS Not Loading**
   - Ensure PostCSS configuration is correct
   - Check if TailwindCSS is properly installed in frontend

4. **Electron Window Not Opening**
   - Check main process build: `npm run build:main`
   - Verify React dev server is running on port 3000

### **Development Tips**

- Use Chrome DevTools in Electron for debugging (Ctrl+Shift+I)
- Check the console for any JavaScript errors
- Monitor network requests in the DevTools
- Use React Developer Tools for component debugging

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Created with ❤️ for priests' communities worldwide.

---

## 🔄 Future Enhancements

- [ ] PDF Export functionality
- [ ] Data backup and restore
- [ ] Advanced reporting system
- [ ] Mobile companion app
- [ ] Cloud sync capabilities
- [ ] Advanced budget planning tools
- [ ] Contribution reminders
- [ ] Multi-community support

## 📞 Support

For support or questions:
- Create an issue on GitHub
- Check the documentation
- Review the troubleshooting guide

---

*This application is designed to help religious communities manage their finances and membership efficiently while maintaining privacy and security.*
