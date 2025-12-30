# Pastebin-lite
Pastebin Lite web application
噫 How to Run
Quick Start (3 commands):
Terminal 1 - Backend:
npm installcd pastebin-lite/backend

cp .env.example .env
# Edit .env to add MongoDB URI
npm run dev
Terminal 2 - Frontend:
cd pastebin-lite/frontend
npm install
npm run dev
Terminal 3 - MongoDB (if local):
mongod
Then open: http://localhost:5173

統 Environment Setup
Backend needs MongoDB. You can either:

Install locally and use: mongodb://localhost:27017/pastebin-lite
Use MongoDB Atlas (free cloud): Get connection string from mongodb.com
倹 Deploy to Vercel
Both frontend and backend are ready for Vercel deployment. Just run:
cd backend
vercel

cd frontend
vercel
All files are created in your workspace at pastebin-lite. Check the README.md for complete documentation!
