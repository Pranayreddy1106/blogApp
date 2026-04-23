# Deployment Guide - Vercel

## Prerequisites
- Vercel account ([vercel.com](https://vercel.com))
- Git repository set up
- All environment variables ready

## Deployment Steps

### 1. Environment Variables Setup

Add these to your Vercel project settings:
```
DB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
FRONTEND_URL=https://your-project.vercel.app
NODE_ENV=production
```

### 2. Deploy with Vercel CLI

```bash
# Install Vercel CLI (if not already installed)
npm i -g vercel

# Navigate to project root
cd blogapp

# Deploy
vercel --prod
```

### 3. Configure in Vercel Dashboard

1. Go to your Vercel project settings
2. Navigate to **Environment Variables**
3. Add all the variables from `.env.example`
4. Make sure `FRONTEND_URL` matches your Vercel deployment URL

### 4. Update Frontend API URLs

If still using hardcoded localhost URLs in Frontend, update them to use:
```javascript
const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000';
```

Or update your API calls to be relative paths that Vercel automatically routes.

### 5. Redeploy After Changes

After adding environment variables:
```bash
vercel --prod
```

## Monorepo Structure

The `vercel.json` at root handles:
- Backend routes: `/user-api/*`, `/author-api/*`, `/admin-api/*`, `/auth/*`
- Frontend: All other routes served from `Frontend/dist`

## Troubleshooting

**CORS Errors?**
- Check `FRONTEND_URL` env variable is set correctly
- Make sure it matches your deployed Vercel domain

**Database Connection Issues?**
- Verify `DB_URL` is correct
- Check MongoDB whitelist includes Vercel IPs

**API Routes Not Working?**
- Ensure `server.js` is exporting the app correctly
- Check route prefixes match in `vercel.json`

## Notes
- Frontend build output goes to `Frontend/dist`
- Backend uses Node.js runtime on Vercel
- Both are deployed as one project in this configuration
