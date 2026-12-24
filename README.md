# 🏫 SaSaNaParLa School Website

သာသနပါလ ပရဟိတဘုန်းတော်ကြီးသင် စာသင်တိုက်နှင့် လူငယ်ဖွံ့ဖြိုးရေးကျောင်းအတွက် အချက်အလက် စီမံခန့်ခွဲရေး website ဖြစ်ပါသည်။

A school information management website for a monastic education and youth development school in Myanmar.

**Live demo:** https://sasanaparla.vercel.app

## ✨ Features

- **8 record lists:** students, students by year, guides, university entrance passers, teachers, donors, novices and nuns
- **Access codes** for separate user and admin areas
- **Admin dashboard** to manage records and control which lists users can see
- **Excel** templates, import and export
- **News and photos** management
- **Backup** and restore with JSON
- **Cloudinary** image storage

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express 5 |
| Views | EJS |
| Database | MongoDB Atlas, Mongoose |
| Sessions | express-session, connect-mongo |
| Uploads | Multer, Cloudinary |
| Excel | SheetJS (xlsx) |
| Hosting | Vercel |

## 🚀 Getting Started

```bash
git clone https://github.com/paingzinyemaung/sasanaparla.git
cd sasanaparla
npm install
npm start
```

Create a `.env` file before starting, then open http://localhost:3000.

```env
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=a_long_random_string
ADMIN_ACCESS_CODE=your_admin_code
USER_ACCESS_CODE=your_user_code
CLOUDINARY_URL=cloudinary://API_KEY:API_SECRET@CLOUD_NAME
NODE_ENV=development
```

> Never commit your `.env` file.

## ☁️ Deploy to Vercel

1. Import the repository into Vercel.
2. Add the environment variables above, with `NODE_ENV=production`.
3. Allow Vercel to reach your database in MongoDB Atlas Network Access.
4. Deploy.

## ⚠️ Known Limitations

- Video upload does not work on Vercel yet.
- Image uploads are limited to 4 MB.
- Deleting a record's image does not remove it from Cloudinary.
