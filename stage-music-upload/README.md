# 🎵 Stage Music Platform

Production-ready music streaming platform with AWS S3 storage and Top 10 Trending feature.

## Features

- 🎵 Multi-language music platform (Hindi, Haryanvi, Rajasthani, Bhojpuri, Punjabi, English)
- 🔥 Top 10 Trending with admin management
- ☁️ AWS S3 cloud storage (141 songs)
- 🎨 Professional admin dashboard
- 📊 Play count tracking
- 🔐 User authentication
- 📱 Mobile responsive design

## Tech Stack

- **Backend**: Node.js + Express
- **Database**: SQLite
- **Storage**: AWS S3
- **Frontend**: HTML5, CSS3, JavaScript
- **Deployment**: Vercel / Railway ready

## Quick Start

```bash
# Install dependencies
npm install

# Start server
npm start
```

Server runs on `http://localhost:3000`

## Environment Variables

Create `.env` file:

```
PORT=3000
NODE_ENV=production
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_REGION=ap-south-1
AWS_S3_BUCKET=stage-music-files
SESSION_SECRET=your_secret_key
```

## Deployment

### Vercel
```bash
vercel
```

### Railway
Connect GitHub repo → Deploy

## License

MIT
