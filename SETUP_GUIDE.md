# 🚀 Krayin CRM - Complete Setup Guide

Step-by-step installation guide for setting up Krayin CRM on Windows.

---

## 📋 Prerequisites

Before you begin, make sure you have:

- ✅ **PHP 8.2+** installed
- ✅ **MySQL 5.7.23+** or **MariaDB 10.2.7+**
- ✅ **Node.js 8.11.3+** and npm
- ✅ **Composer 2.5+**
- ✅ **Git** (for cloning)
- ✅ At least **3 GB RAM**

---

## 🔧 Step-by-Step Installation

### Step 1️⃣: Clone the Repository

Open PowerShell and run:

```powershell
git clone https://github.com/saw7070/CRM.git
cd CRM
```

---

### Step 2️⃣: Enable Required PHP Extensions

Check your PHP configuration file location:

```powershell
php --ini
```

**Example output**: `Loaded Configuration File: C:\Program Files\php\php-8.4.13\php.ini`

#### Enable `intl` Extension:

1. Open `php.ini` with **Administrator privileges**
2. Find: `;extension=intl`
3. Change to: `extension=intl` (remove semicolon)
4. Save file

#### Enable `gd` Extension:

1. Find: `;extension=gd`
2. Change to: `extension=gd` (remove semicolon)
3. Save file

#### Verify Extensions:

```powershell
php -m | Select-String "intl"
php -m | Select-String "gd"
```

**Both should display the extension name if enabled successfully.**

---

### Step 3️⃣: Install PHP Dependencies

```powershell
composer install
```

**If you see errors about missing extensions**, go back to Step 2 and enable them properly.

---

### Step 4️⃣: Create Environment File

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

---

### Step 5️⃣: Create MySQL Database

Open MySQL command line or use a GUI tool like phpMyAdmin:

```powershell
mysql -u root -p
```

Then create the database:

```sql
CREATE DATABASE laravel-crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

---

### Step 6️⃣: Configure Environment File

Open `.env` file in a text editor and update these settings:

```env
# Application Settings
APP_NAME="Krayin CRM"
APP_URL=http://localhost:8000
APP_TIMEZONE=Asia/Kuala_Lumpur
APP_LOCALE=en
APP_CURRENCY=MYR

# Database Settings
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel-crm
DB_USERNAME=root
DB_PASSWORD=your_mysql_password_here
DB_PREFIX=
```

**⚠️ Important**: Replace `your_mysql_password_here` with your actual MySQL password!

---

### Step 7️⃣: Generate Application Key

```powershell
php artisan key:generate
```

This will automatically add `APP_KEY` to your `.env` file.

---

### Step 8️⃣: Run Krayin CRM Installation

```powershell
php artisan krayin-crm:install
```

#### You'll be prompted for the following information:

| Prompt | What to Enter | Example |
|--------|--------------|---------|
| **Application name** | Press Enter (default) | Krayin CRM |
| **Application URL** | Press Enter (default) | http://localhost:8000 |
| **Default locale** | Choose language | English |
| **Default currency** | Choose currency | Malaysian Ringgit (MYR) |
| **Database connection** | Choose database | mysql |
| **Database host** | Press Enter (default) | 127.0.0.1 |
| **Database port** | Press Enter (default) | 3306 |
| **Database name** | Enter your DB name | laravel-crm |
| **Database prefix** | Press Enter (leave empty) | _(empty)_ |
| **Database username** | Enter MySQL username | root |
| **Database password** | Enter MySQL password | your_password |
| **Admin name** | Enter your name | Admin |
| **Admin email** | Enter your email | admin@example.com |
| **Admin password** | Enter password (min 8 chars) | YourSecurePassword123 |
| **Confirm password** | Re-enter password | YourSecurePassword123 |

**⏳ Wait for installation to complete** (this may take a few minutes)

---

### Step 9️⃣: Install Frontend Dependencies

```powershell
npm install
```

---

### Step 🔟: Build Frontend Assets

For **production** (recommended):

```powershell
npm run build
```

For **development** (with hot reload):

```powershell
npm run dev
```

---

### Step 1️⃣1️⃣: Start the Development Server

```powershell
php artisan serve
```

**✅ Server is now running!**

You should see:
```
INFO  Server running on [http://127.0.0.1:8000].
Press Ctrl+C to stop the server
```

---

## 🌐 Access Your CRM

### Admin Panel Login

1. Open your browser
2. Go to: **http://localhost:8000/admin/login**
3. Login with:
   - **Email**: The email you set during installation
   - **Password**: The password you set during installation

### Default Test Credentials

If you used the default during installation:
- **Email**: `admin@example.com`
- **Password**: `admin123`

**🔒 Security Tip**: Change the default password immediately after first login!

---

## 🐛 Troubleshooting Common Issues

### Issue 1: "Class NumberFormatter not found"

**Cause**: `intl` extension not enabled

**Solution**:
1. Open `php.ini` as administrator
2. Find `;extension=intl`
3. Remove semicolon: `extension=intl`
4. Verify: `php -m | Select-String "intl"`
5. **Restart PowerShell**
6. Stop server (Ctrl+C) and restart: `php artisan serve`

---

### Issue 2: "ext-gd is missing from your system"

**Cause**: `gd` extension not enabled

**Solution**:
1. Open `php.ini` as administrator
2. Find `;extension=gd`
3. Remove semicolon: `extension=gd`
4. Verify: `php -m | Select-String "gd"`
5. Restart terminal

---

### Issue 3: "Access denied for user 'root'@'localhost'"

**Cause**: Incorrect database credentials

**Solution**:
1. Open `.env` file
2. Check `DB_USERNAME` and `DB_PASSWORD`
3. Test connection: `mysql -u root -p`
4. If password wrong, update `.env` with correct password

---

### Issue 4: "Base table or view not found"

**Cause**: Database migrations not run

**Solution**:
```powershell
php artisan migrate:fresh --seed
```

---

### Issue 5: "Port 8000 already in use"

**Cause**: Another application using port 8000

**Solution**: Use different port
```powershell
php artisan serve --port=8080
```
Then access: `http://localhost:8080`

---

### Issue 6: Changes not showing after restart

**Solution**: Clear all caches
```powershell
php artisan config:clear
php artisan cache:clear
php artisan view:clear
php artisan route:clear
```

Then restart server:
```powershell
php artisan serve
```

---

## 🔄 Useful Commands

### Clear Caches
```powershell
php artisan config:clear    # Clear configuration cache
php artisan cache:clear     # Clear application cache
php artisan view:clear      # Clear compiled views
php artisan route:clear     # Clear route cache
```

### Optimize for Production
```powershell
php artisan config:cache    # Cache configuration
php artisan route:cache     # Cache routes
php artisan view:cache      # Cache views
```

### Database Commands
```powershell
php artisan migrate         # Run migrations
php artisan migrate:fresh   # Drop all tables and re-migrate
php artisan db:seed         # Seed database
```

---

## 📊 Quick Reference

### File Locations

| Item | Location |
|------|----------|
| Environment config | `.env` |
| PHP config | `C:\Program Files\php\php-x.x.x\php.ini` |
| Application root | `C:\Users\...\CRM\` |
| Public files | `public\` |
| Logs | `storage\logs\` |

### URLs

| Page | URL |
|------|-----|
| Frontend | http://localhost:8000 |
| Admin Login | http://localhost:8000/admin/login |
| Admin Dashboard | http://localhost:8000/admin/dashboard |

### Default Ports

| Service | Port |
|---------|------|
| Laravel | 8000 |
| MySQL | 3306 |
| Alternative Laravel | 8080 |

---

## ✅ Installation Checklist

Use this checklist to track your progress:

- [ ] PHP 8.2+ installed
- [ ] MySQL installed and running
- [ ] Node.js and npm installed
- [ ] Composer installed
- [ ] Repository cloned
- [ ] `intl` extension enabled
- [ ] `gd` extension enabled
- [ ] `composer install` completed
- [ ] `.env` file created
- [ ] Database created
- [ ] `.env` configured with DB credentials
- [ ] `php artisan key:generate` executed
- [ ] `php artisan krayin-crm:install` completed
- [ ] `npm install` completed
- [ ] `npm run build` completed
- [ ] `php artisan serve` running
- [ ] Successfully logged into admin panel

---

## 🎯 Next Steps After Installation

1. **Change Default Password**
   - Login to admin panel
   - Go to profile settings
   - Update password

2. **Configure Email Settings**
   - Go to Settings → Configuration
   - Update mail settings for notifications

3. **Set Up Your Team**
   - Go to Settings → Users
   - Create user accounts for your team

4. **Customize Lead Pipelines**
   - Go to Settings → Pipelines
   - Create custom stages for your sales process

5. **Import Your Data**
   - Go to Settings → Data Transfer
   - Import contacts, leads, products

6. **Explore Features**
   - Create test leads
   - Try email integration
   - Set up web forms
   - Configure workflows

---

## 📚 Additional Resources

- **Official Documentation**: https://devdocs.krayincrm.com
- **GitHub Repository**: https://github.com/krayin/laravel-crm
- **Community Forum**: https://forums.krayincrm.com
- **Video Tutorials**: Check YouTube for Krayin CRM tutorials
- **Support**: sales@krayincrm.com

---

## 💡 Pro Tips

### 1. Regular Backups
```powershell
# Backup database
mysqldump -u root -p laravel-crm > backup.sql
```

### 2. Keep Dependencies Updated
```powershell
composer update
npm update
```

### 3. Monitor Logs
Check `storage/logs/laravel.log` for errors

### 4. Use Queue Workers for Better Performance
```powershell
php artisan queue:work
```

### 5. Schedule Tasks
Add to Windows Task Scheduler:
```
php artisan schedule:run
```

---

## 🎉 Congratulations!

You've successfully set up Krayin CRM! 🚀

If you encounter any issues not covered in this guide:
1. Check the official documentation
2. Search the community forum
3. Review GitHub issues
4. Contact support

**Happy CRM-ing!** 💼✨

---

*Last updated: November 2025*
