# Deployment Guide

## Frontend Deployment (Vercel)

1. **Connect Repository**:
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository
   - Select the root directory

2. **Configure Project**:
   - Build Command: Leave empty (static HTML)
   - Output Directory: Leave empty
   - Install Command: Leave empty

3. **Deploy**:
   - Click "Deploy"
   - Your frontend will be available at: `https://your-project-name.vercel.app`

## Backend Deployment (Render)

1. **Create Web Service**:
   - Go to [Render Dashboard](https://render.com/dashboard)
   - Click "New" → "Web Service"
   - Connect your GitHub repository

2. **Configure Service**:
   - **Name**: `law-ai-chatbot-backend`
   - **Environment**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python backend/index.py`
   - **Plan**: Free (or paid for better performance)

3. **Environment Variables**:
   Add these in the Render dashboard:
   ```
   GEMINI_API_KEY=your_actual_api_key_here
   PORT=10000
   PYTHON_VERSION=3.9.16
   ```

4. **Deploy**:
   - Click "Create Web Service"
   - Your backend will be available at: `https://your-service-name.onrender.com`

## Update Frontend Configuration

After deployment, update the backend URL in your frontend:

1. Find the API_BASE_URL in `law_ai_chatbot.html`
2. Replace it with your Render backend URL
3. Redeploy the frontend to Vercel

## Important Security Notes

- Never commit your actual API keys to the repository
- Use environment variables for all sensitive data
- Consider using a `.env` file locally and environment variables in production