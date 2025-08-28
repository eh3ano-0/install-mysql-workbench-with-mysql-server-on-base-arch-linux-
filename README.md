#step by step guide to install mysql workbench with mysql server on base arch linux


# راهنمای قدم به قدم نصب Mysql workbench همراه با  mysql server روی لینوکس های آرچ بیس

# Step-by-Step Guide to Install MySQL Server and MySQL Workbench on Arch Linux-based Distributions

This guide provides a comprehensive, step-by-step process for installing Oracle's MySQL Server and MySQL Workbench on Arch Linux and derivatives like Manjaro. Note that Arch Linux officially recommends MariaDB as a drop-in replacement for MySQL due to its community-driven development and compatibility. However, if you specifically need Oracle's MySQL (e.g., for certain features or compatibility), you can install it from the Arch User Repository (AUR). 

**Important Warnings:**
- Installing from the AUR involves compiling from source, which can take several hours depending on your hardware.
- Ensure your system is up-to-date and you have sufficient disk space (at least 10-20 GB free recommended for compilation).
- This process requires administrative privileges (sudo) and basic familiarity with the terminal.
- Always back up important data before making system changes.
- After installation, change the temporary root password immediately for security reasons.

If you encounter issues, refer to the official Arch Wiki: [MySQL on ArchWiki](https://wiki.archlinux.org/title/MySQL).

---

# راهنمای گام‌به‌گام نصب MySQL Server و MySQL Workbench روی توزیع‌های مبتنی بر Arch Linux

این راهنما یک فرآیند جامع و گام‌به‌گام برای نصب MySQL Server اوراکل و MySQL Workbench روی Arch Linux و مشتقات آن مانند Manjaro ارائه می‌دهد. توجه کنید که Arch Linux به طور رسمی MariaDB را به عنوان جایگزین مستقیم MySQL توصیه می‌کند، زیرا توسعه جامعه‌محور دارد و سازگاری کامل ارائه می‌دهد. با این حال، اگر به طور خاص به MySQL اوراکل نیاز دارید (مثلاً برای ویژگی‌های خاص یا سازگاری)، می‌توانید آن را از Arch User Repository (AUR) نصب کنید.

**هشدارهای مهم:**
- نصب از AUR شامل کامپایل از منبع است که بسته به سخت‌افزار شما ممکن است چند ساعت طول بکشد.
- مطمئن شوید سیستم شما به‌روز است و فضای دیسک کافی دارید (حداقل ۱۰-۲۰ گیگابایت آزاد توصیه می‌شود برای کامپایل).
- این فرآیند نیاز به مجوزهای اداری (sudo) و آشنایی اولیه با ترمینال دارد.
- همیشه قبل از تغییرات سیستم، از داده‌های مهم پشتیبان بگیرید.
- پس از نصب، رمز عبور موقت root را بلافاصله برای دلایل امنیتی تغییر دهید.

اگر با مشکلی مواجه شدید، به ویکی رسمی Arch مراجعه کنید: [MySQL در ArchWiki](https://wiki.archlinux.org/title/MySQL).

---

## English Version

### Part 0: Updating the System
Before installing any packages, it's crucial to update your system to ensure all dependencies are current and to avoid conflicts.

```bash
sudo pacman -Syyu
```

- This command synchronizes the package databases (`-Syy`) and upgrades all installed packages (`-u`).
- Confirm any prompts and reboot if necessary (e.g., if the kernel is updated).

### Part 1: Installing Software Dependencies
Install required tools for building from AUR and managing passwords securely.

```bash
sudo pacman -S git gnome-keyring
```

- `git`: Used to clone the AUR repository.
- `gnome-keyring`: Helps in securely storing passwords, especially useful for MySQL Workbench.

### Part 2: Compile and Install MySQL Server
MySQL is available in the AUR, so we'll build it from source.

**Note:** This step can take 2-4 hours or more. Be patient and ensure your system doesn't overheat or run out of resources.

```bash
git clone https://aur.archlinux.org/mysql.git
cd mysql
makepkg -si
```

- `git clone`: Downloads the package build files.
- `makepkg -si`: Builds the package (`-s` resolves dependencies) and installs it (`-i`).
- If you encounter build errors, check for missing dependencies or consult the AUR comments.

### Part 3: Install MySQL Workbench
MySQL Workbench is available in the official repositories.

```bash
sudo pacman -S mysql-workbench
```

- This installs the graphical tool for managing MySQL databases.
- Ensure MySQL Server is installed first for full functionality.

### Part 4: Setting Up the Database
Initialize the MySQL data directory.

```bash
sudo rm -rf /var/lib/mysql  # Caution: This deletes any existing MySQL data!
sudo mysqld --initialize --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

- The first command removes any old data directory (use with caution!).
- The second initializes the database. Upon success, it will display a temporary root password on the screen—copy and save it securely!
- If errors occur, check permissions or disk space.

### Part 5: Enabling the Service
Start and enable the MySQL service to run on boot.

```bash
sudo systemctl enable --now mysqld
```

- `enable`: Sets the service to start automatically on boot.
- `--now`: Starts the service immediately.
- Verify status with `sudo systemctl status mysqld`.

### Part 6: Verifying the Installation
Log in to MySQL to confirm it's working.

```bash
mysql -u root -p
```

- Enter the temporary password from Part 4.
- Once logged in, you should see the MySQL prompt (`mysql>`).
- **Security Step:** Immediately change the root password:
  ```sql
  ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourNewStrongPassword';
  FLUSH PRIVILEGES;
  EXIT;
  ```
- Replace `'YourNewStrongPassword'` with a secure password.

### Part 7: Setting Up MySQL Workbench
1. Launch MySQL Workbench from your application menu or via terminal: `mysql-workbench`.
2. It should show a local connection (e.g., "Local instance 3306").
3. Right-click the connection > Edit Connection.
4. Enter the root username and the temporary password from Part 4.
5. Click "Store in Keychain" (or equivalent) to securely save the password.
6. Set up a new keychain password if prompted.
7. Test the connection. If it fails, ensure the MySQL service is running and ports are open.
8. After connecting, update the password in Workbench to match any changes made in Part 6.

**Troubleshooting Tips:**
- If Workbench doesn't connect: Check firewall rules (`sudo ufw allow 3306` if using UFW, though Arch uses firewalld or none by default).
- For remote access, edit `/etc/my.cnf` and set `bind-address=0.0.0.0`, then restart the service.
- Common errors: Missing libraries—install them via pacman if prompted.

---

## نسخه فارسی

### بخش ۰: به‌روزرسانی سیستم
قبل از نصب هر بسته‌ای، ضروری است سیستم خود را به‌روزرسانی کنید تا تمام وابستگی‌ها جاری باشند و از تعارضات جلوگیری شود.

```bash
sudo pacman -Syyu
```

- این دستور پایگاه داده‌های بسته را همگام‌سازی می‌کند (`-Syy`) و تمام بسته‌های نصب‌شده را ارتقا می‌دهد (`-u`).
- هر پرامپتی را تأیید کنید و در صورت لزوم (مثلاً اگر هسته به‌روزرسانی شود) سیستم را ریبوت کنید.

### بخش ۱: نصب وابستگی‌های نرم‌افزاری
ابزارهای لازم برای ساخت از AUR و مدیریت امن رمزهای عبور را نصب کنید.

```bash
sudo pacman -S git gnome-keyring
```

- `git`: برای کلون کردن مخزن AUR استفاده می‌شود.
- `gnome-keyring`: در ذخیره امن رمزهای عبور کمک می‌کند، به ویژه برای MySQL Workbench مفید است.

### بخش ۲: کامپایل و نصب MySQL Server
MySQL در AUR موجود است، بنابراین آن را از منبع کامپایل می‌کنیم.

**توجه:** این مرحله ممکن است ۲-۴ ساعت یا بیشتر طول بکشد. صبور باشید و مطمئن شوید سیستم بیش از حد گرم نشود یا منابع تمام نشود.

```bash
git clone https://aur.archlinux.org/mysql.git
cd mysql
makepkg -si
```

- `git clone`: فایل‌های ساخت بسته را دانلود می‌کند.
- `makepkg -si`: بسته را می‌سازد (`-s` وابستگی‌ها را حل می‌کند) و نصب می‌کند (`-i`).
- اگر با خطاهای ساخت مواجه شدید، وابستگی‌های گم‌شده را چک کنید یا نظرات AUR را ببینید.

### بخش ۳: نصب MySQL Workbench
MySQL Workbench در مخازن رسمی موجود است.

```bash
sudo pacman -S mysql-workbench
```

- این دستور ابزار گرافیکی برای مدیریت پایگاه‌های داده MySQL را نصب می‌کند.
- مطمئن شوید MySQL Server ابتدا نصب شده باشد برای عملکرد کامل.

### بخش ۴: تنظیم پایگاه داده
دایرکتوری داده MySQL را مقداردهی اولیه کنید.

```bash
sudo rm -rf /var/lib/mysql  # احتیاط: این هر داده MySQL موجود را حذف می‌کند!
sudo mysqld --initialize --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

- دستور اول هر دایرکتوری داده قدیمی را حذف می‌کند (با احتیاط استفاده کنید!).
- دستور دوم پایگاه داده را مقداردهی اولیه می‌کند. در صورت موفقیت، یک رمز عبور موقت root روی صفحه نمایش داده می‌شود—آن را کپی و امن ذخیره کنید!
- اگر خطایی رخ داد، مجوزها یا فضای دیسک را چک کنید.

### بخش ۵: فعال کردن سرویس
سرویس MySQL را شروع و برای اجرا در بوت فعال کنید.

```bash
sudo systemctl enable --now mysqld
```

- `enable`: سرویس را برای شروع خودکار در بوت تنظیم می‌کند.
- `--now`: سرویس را بلافاصله شروع می‌کند.
- وضعیت را با `sudo systemctl status mysqld` بررسی کنید.

### بخش ۶: تأیید نصب
به MySQL وارد شوید تا مطمئن شوید کار می‌کند.

```bash
mysql -u root -p
```

- رمز عبور موقت از بخش ۴ را وارد کنید.
- پس از ورود، پرامپت MySQL (`mysql>`) را باید ببینید.
- **گام امنیتی:** بلافاصله رمز عبور root را تغییر دهید:
  ```sql
  ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourNewStrongPassword';
  FLUSH PRIVILEGES;
  EXIT;
  ```
- `'YourNewStrongPassword'` را با یک رمز عبور امن جایگزین کنید.

### بخش ۷: تنظیم MySQL Workbench
۱. MySQL Workbench را از منوی برنامه‌ها یا از طریق ترمینال اجرا کنید: `mysql-workbench`.
۲. باید یک اتصال محلی نشان دهد (مثلاً "Local instance 3306").
۳. روی اتصال راست‌کلیک کنید > Edit Connection.
۴. نام کاربری root و رمز عبور موقت از بخش ۴ را وارد کنید.
۵. روی "Store in Keychain" (یا معادل) کلیک کنید تا رمز عبور امن ذخیره شود.
۶. اگر خواسته شد، یک رمز عبور جدید برای keychain تنظیم کنید.
۷. اتصال را تست کنید. اگر شکست خورد، مطمئن شوید سرویس MySQL در حال اجرا است و پورت‌ها باز هستند.
۸. پس از اتصال، رمز عبور را در Workbench به‌روزرسانی کنید تا با تغییرات بخش ۶ مطابقت داشته باشد.

**نکات عیب‌یابی:**
- اگر Workbench متصل نشود: قوانین فایروال را چک کنید (`sudo ufw allow 3306` اگر از UFW استفاده می‌کنید، هرچند Arch به طور پیش‌فرض firewalld یا هیچی ندارد).
- برای دسترسی remoto، فایل `/etc/my.cnf` را ویرایش کنید و `bind-address=0.0.0.0` تنظیم کنید، سپس سرویس را ری‌استارت کنید.
- خطاهای رایج: کتابخانه‌های گم‌شده—اگر خواسته شد، آن‌ها را از طریق pacman نصب کنید.

