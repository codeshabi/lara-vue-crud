# Laravel + Vue.js CRUD Application

A modern, full-stack CRUD application built with Laravel 11, Vue.js 3, TypeScript, and Inertia.js, featuring a beautiful UI powered by Shadcn UI components.

![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel)
![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=for-the-badge&logo=vue.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![Inertia.js](https://img.shields.io/badge/Inertia.js-1.x-9553E9?style=for-the-badge&logo=inertia)

## ✨ Features

- **🔐 Authentication System**
  - User registration & login
  - Email verification
  - Password reset functionality
  - Profile management

- **📦 Product Management**
  - Create, read, update, delete products
  - Responsive data tables
  - Search and filtering
  - Form validation

- **🎨 Modern UI/UX**
  - Dark/light mode toggle
  - Responsive design
  - Toast notifications
  - Loading states

- **⚙️ Settings**
  - Profile information updates
  - Password changes
  - Appearance preferences

## 🛠️ Tech Stack

### Backend
- **Laravel 11** - PHP framework
- **MySQL** - Database
- **Pest PHP** - Testing framework
- **Laravel Sanctum** - API authentication

### Frontend
- **Vue.js 3** - JavaScript framework
- **TypeScript** - Type safety
- **Inertia.js** - Bridge between Laravel & Vue
- **Shadcn UI** - Component library
- **Tailwind CSS** - Utility-first CSS
- **Vite** - Build tool

## 🚀 Quick Start

### Prerequisites
- PHP 8.2+
- Composer
- Node.js 18+
- MySQL 8.0+
- Laravel Herd or similar (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/codeshabi/lara-vue-crud.git
   cd lara-vue-crud
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Database setup**
   ```bash
   # Create database and update .env
   php artisan migrate
   php artisan db:seed
   ```

6. **Build assets**
   ```bash
   npm run build
   # or for development
   npm run dev
   ```

7. **Start the server**
   ```bash
   php artisan serve
   ```

Visit `http://localhost:8000` to see the application.

## 📁 Project Structure

```
├── app/
│   ├── Http/Controllers/
│   │   ├── Auth/          # Authentication controllers
│   │   ├── Settings/      # Settings controllers
│   │   └── ProductController.php
│   ├── Models/
│   └── Http/Requests/     # Form requests
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── js/
│   │   ├── components/    # Vue components
│   │   ├── layouts/       # Layout components
│   │   ├── pages/         # Inertia pages
│   │   └── lib/           # Utilities & types
│   └── views/
├── routes/
│   ├── web.php           # Web routes
│   ├── auth.php          # Auth routes
│   └── settings.php      # Settings routes
└── tests/
    ├── Feature/
    └── Unit/
```

## 🧪 Testing

Run the test suite:

```bash
# Run all tests
./vendor/bin/pest

# Run with coverage
./vendor/bin/pest --coverage

# Run specific test
./vendor/bin/pest tests/Feature/ProductTest.php
```

## 🎯 Available Routes

| Method | URI | Description |
|--------|-----|-------------|
| GET | `/` | Dashboard |
| GET | `/login` | Login page |
| GET | `/register` | Registration page |
| GET | `/products` | Product listing |
| GET | `/products/create` | Create product form |
| POST | `/products` | Store new product |
| GET | `/products/{id}/edit` | Edit product form |
| PUT | `/products/{id}` | Update product |
| DELETE | `/products/{id}` | Delete product |
| GET | `/settings/profile` | Profile settings |
| GET | `/settings/password` | Password settings |
| GET | `/settings/appearance` | Appearance settings |

## 🔧 Development

### Code Style
- **PHP**: PSR-12 standard with Laravel conventions
- **JavaScript/TypeScript**: ESLint + Prettier
- **CSS**: Tailwind CSS with custom components

### Available Scripts
```bash
# Development
npm run dev          # Start Vite dev server
npm run build        # Build for production

# Code quality
npm run lint         # Run ESLint
npm run format       # Format with Prettier

# Testing
./vendor/bin/pest    # Run PHP tests
npm run test         # Run frontend tests (if configured)
```

## 🎨 UI Components

The application uses Shadcn UI components including:
- **Button** - Various button styles
- **Card** - Content containers
- **Table** - Data display
- **Form** - Input fields, validation
- **Dialog** - Modals and confirmations
- **Toast** - Notifications
- **Dropdown** - Navigation menus

## 🔐 Environment Variables

Key environment variables to configure:

```env
APP_NAME="Laravel Vue CRUD"
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_vue_crud
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## 🙏 Acknowledgments

- [Laravel](https://laravel.com) - The PHP framework for web artisans
- [Vue.js](https://vuejs.org) - The progressive JavaScript framework
- [Inertia.js](https://inertiajs.com) - Modern monolithic web apps
- [Shadcn UI](https://ui.shadcn.com) - Beautifully designed components
- [Tailwind CSS](https://tailwindcss.com) - A utility-first CSS framework

---

**Built with ❤️ by [codeshabi](https://github.com/codeshabi)**