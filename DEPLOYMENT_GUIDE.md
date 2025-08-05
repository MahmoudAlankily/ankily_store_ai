# 🚀 Ankily Store AI - Production Deployment Guide

This guide will walk you through deploying your Django e-commerce project to production with HTTPS, custom domain, and optimized performance.

## 📋 Prerequisites

- Domain name (e.g., ankily-store-ai.com)
- GitHub account
- Stripe account for payments
- Email service (Gmail SMTP recommended)

## 🎯 Deployment Options

### Option 1: Render (Recommended - Free Tier Available)

#### 1.1 Setup Render Account
1. Go to [render.com](https://render.com)
2. Sign up with GitHub
3. Create a new Web Service

#### 1.2 Deploy to Render
1. Push your code to GitHub
2. Connect GitHub repository to Render
3. Use these settings:
   - **Environment**: Python
   - **Build Command**: `./build.sh`
   - **Start Command**: `gunicorn ankily_store_ai.wsgi:application`
   - **Instance Type**: Free (or Starter for better performance)

#### 1.3 Environment Variables
Add these environment variables in Render dashboard:
```bash
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=your-domain.com,www.your-domain.com
DATABASE_URL=your-database-url
STRIPE_PUBLISHABLE_KEY=pk_test_your_key
STRIPE_SECRET_KEY=sk_test_your_key
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

### Option 2: PythonAnywhere (Free Tier)

#### 2.1 Setup PythonAnywhere
1. Go to [pythonanywhere.com](https://www.pythonanywhere.com)
2. Sign up for free account
3. Create a new web app

#### 2.2 Configure PythonAnywhere
1. Upload your code via GitHub or file upload
2. Set virtual environment
3. Configure WSGI file at `/var/www/yourusername_pythonanywhere_com_wsgi.py`

## 🔗 Domain & SSL Configuration

### 3.1 Custom Domain Setup

#### For Render:
1. Go to Render dashboard → Your service → Settings
2. Add custom domain: `your-domain.com`
3. Add CNAME record in your DNS:
   ```
   Type: CNAME
   Name: @
   Value: your-service.onrender.com
   ```

#### For PythonAnywhere:
1. Go to Web tab → Configuration
2. Add your domain in "Custom domains" section
3. Configure DNS A record to point to PythonAnywhere IP

### 3.2 SSL Certificate (HTTPS)

#### Render (Automatic):
- SSL is automatically configured when using custom domains
- Certificate is provided by Let's Encrypt

#### PythonAnywhere:
- SSL certificates are automatically provided
- Enable HTTPS in web app settings

### 3.3 DNS Configuration Example (Cloudflare)
```
Type: A
Name: @
Value: [Your server IP]

Type: CNAME
Name: www
Value: your-domain.com

Type: MX (for email)
Name: @
Value: [Your email provider MX records]
```

## 🗄️ Database Configuration

### 4.1 PostgreSQL (Production)
```bash
# Install PostgreSQL
sudo apt-get install postgresql postgresql-contrib

# Create database
sudo -u postgres psql
CREATE DATABASE ankily_store_ai;
CREATE USER ankily_user WITH PASSWORD 'your-password';
GRANT ALL PRIVILEGES ON DATABASE ankily_store_ai TO ankily_user;
```

### 4.2 Environment Variables Update
```bash
DATABASE_URL=postgres://username:password@localhost:5432/ankily_store_ai
```

## 🚀 Performance Optimization

### 5.1 Static Files Optimization
```bash
# Collect static files
python manage.py collectstatic --noinput

# Compress images
pip install pillow
# Use PIL to compress images on upload
```

### 5.2 Caching Configuration
```python
# In settings_production.py
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
    }
}
```

### 5.3 CDN Setup (Optional)
- Use Cloudflare for static files
- Configure AWS S3 for media files

## 📧 Email Configuration

### 6.1 Gmail SMTP Setup
```bash
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

## 💳 Payment Configuration

### 7.1 Stripe Setup
1. Create Stripe account at [stripe.com](https://stripe.com)
2. Get API keys from dashboard
3. Configure webhook endpoints:
   - Production: `https://your-domain.com/webhooks/stripe/`
4. Test with Stripe test cards

## 🔧 Final Production Checklist

### 8.1 Security Checklist
- [ ] Change DEBUG to False
- [ ] Set strong SECRET_KEY
- [ ] Configure ALLOWED_HOSTS
- [ ] Enable HTTPS redirect
- [ ] Set secure cookie settings
- [ ] Configure CSRF protection

### 8.2 Performance Checklist
- [ ] Collect static files
- [ ] Optimize images
- [ ] Enable caching
- [ ] Configure CDN (optional)
- [ ] Set up monitoring

### 8.3 Testing Checklist
- [ ] Test entire purchase flow
- [ ] Verify email notifications
- [ ] Check mobile responsiveness
- [ ] Test payment processing
- [ ] Verify admin functionality

## 🐛 Troubleshooting

### Common Issues

#### Static files not loading
```bash
python manage.py collectstatic --noinput
```

#### Database connection issues
```bash
# Check database URL
echo $DATABASE_URL
```

#### SSL certificate issues
- Ensure DNS propagation is complete
- Check certificate status in hosting dashboard

## 📊 Monitoring & Maintenance

### 9.1 Monitoring Tools
- **Uptime Robot**: Monitor site availability
- **Google Analytics**: Track user behavior
- **Sentry**: Error tracking and performance monitoring

### 9.2 Regular Maintenance
- Update dependencies monthly
- Backup database weekly
- Monitor server resources
- Review security logs

## 🎯 Quick Start Commands

```bash
# Deploy to Render
git add .
git commit -m "Production ready"
git push origin main

# Deploy to PythonAnywhere
pa_autoconfigure_django.py https://github.com/yourusername/ankily_store_ai.git

# Update production
git pull origin main
python manage.py migrate
python manage.py collectstatic --noinput
```

## 📞 Support

For deployment issues:
1. Check logs in hosting dashboard
2. Verify environment variables
3. Test with DEBUG=True temporarily
4. Check domain DNS settings

---

**🎉 Your e-commerce site is now ready for production!**
