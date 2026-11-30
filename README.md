# Task Management System

A comprehensive web-based task management system built with PHP and MySQL, designed to help users organize and track their tasks efficiently.

## Features

- 👤 User Authentication (Register/Login)
- 📋 Task Management with Progress Tracking
- 🌟 Premium Subscription System
- 🔔 Real-time Notification System
- 📱 Responsive Design
- 📞 Contact System with Phone Support
- 👤 User Profile Management

## Database Structure

- `users` - User accounts with premium status
- `taches` - Task management with progress tracking
- `premium_subscriptions` - Secure payment and subscription handling
- `notifications` - System notifications for task updates
- `contact_messages` - Contact form submissions with phone support

## Requirements

- PHP 8.2 or higher with the `mysqli` extension
- MariaDB 10.4 or higher and the `mariadb` command-line client
- Modern web browser

## Installation

1. Clone the repository:
```bash
git clone https://github.com/b4d33r/Task_Management_System_2024.git
cd Task_Management_System_2024
```

2. Import the schema from the repository root. The SQL file creates and selects the `website` database. Use a database account with permission to create the database and its tables.

   ```bash
   mariadb -u YOUR_DATABASE_USER -p < database/schema.sql
   ```

3. Update `db.php` with the database host, username, and password, and set `$dbname` to `website`. Keep your local credentials out of Git.

4. Start the PHP development server from the repository root.

   ```bash
   php -S 127.0.0.1:8000
   ```

5. Open <http://127.0.0.1:8000/> and register a local account. The built-in PHP server is for local development.

## Directory Structure

```
Task_Management_System_2024/
├── css/              # Stylesheet files
├── database/         # Contains schema.sql
├── images/          # Image assets
├── js/              # JavaScript files
├── .gitignore       # Git ignore rules
├── LICENSE          # MIT License
├── README.md        # Project documentation
├── contact.php      # Contact form
├── dashboard.php    # Main dashboard
├── db.php           # Database configuration
├── index.html       # Landing page
├── login.php        # User authentication
├── notif.php        # Notifications
├── premium.php      # Premium features
├── profil.php       # User profile
└── register.php     # User registration
```

## Security Features

- Password hashing with bcrypt
- SQL injection prevention
- XSS protection
- Secure payment information storage
- Premium subscription management

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, please use the GitHub issues system or contact us through the application's contact form.
