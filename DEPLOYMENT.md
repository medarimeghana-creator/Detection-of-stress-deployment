# Render Deployment Guide

## Pre-deployment Checklist ✅

### 1. Database Setup
- Set up a MySQL database (consider PlanetScale, Railway, or Render's PostgreSQL)
- Update your database schema on the cloud database
- Note down connection details

### 2. Environment Variables
Add these to your Render service:
```
SECRET_KEY=your-random-secret-key-here
MYSQL_HOST=your-database-host
MYSQL_USER=your-database-username  
MYSQL_PASSWORD=your-database-password
MYSQL_DB=stress
RENDER=true
```

### 3. Files Modified
- ✅ Procfile created
- ✅ requirements.txt updated with secure versions
- ✅ stress.py modified for environment variables
- ✅ Camera functionality disabled for cloud deployment

## Deployment Steps

1. **Push to GitHub**
   - Create a new repository
   - Push your code (exclude myenv/ folder)

2. **Create Render Service**
   - Connect your GitHub repository
   - Choose "Web Service"
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python stress.py`

3. **Set Environment Variables**
   - Add all variables listed above in Render dashboard

4. **Deploy**
   - Render will automatically deploy your app

## Known Limitations
- Camera/webcam functionality disabled (cloud servers don't have cameras)
- You'll need a cloud database instead of localhost MySQL
- File uploads will be temporary (consider cloud storage for persistence)

## Recommended Next Steps
1. Set up cloud database
2. Consider using PostgreSQL instead of MySQL (better Render support)
3. Add cloud storage for uploaded images
4. Implement proper error handling for missing camera