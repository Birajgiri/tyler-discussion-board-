# Tyler, The Creator Discussion Board 🎨

A full-stack discussion board web application themed around Tyler, The Creator's music and aesthetic. Built with Node.js, Express, React, and MongoDB.

![Tyler Theme](https://img.shields.io/badge/Theme-Tyler%20The%20Creator-015a2c?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## 🚀 Features

- **User Authentication** - Secure registration and login system
- **Discussion Threads** - Create and participate in discussions
- **Post Comments** - Reply and interact with other users
- **Tyler Theme** - Custom styling inspired by Tyler, The Creator's aesthetic
- **Responsive Design** - Mobile-friendly Bootstrap UI with hamburger navigation
- **Real-time Updates** - Dynamic content loading
- **MongoDB Integration** - Persistent data storage

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Bootstrap 5
- Custom CSS with Tyler, The Creator color scheme (#015a2c)
- Responsive hamburger navigation

**Backend:**
- Node.js
- Express.js
- MongoDB with Mongoose
- bcrypt for password hashing
- CORS enabled

**Database:**
- MongoDB (discussion_board database)
- User, Post, and Discussion models

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Birajgiri/tyler-discussion-board.git
   cd tyler-discussion-board
   ```

2. **Install backend dependencies**
   ```bash
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd discussion-board
   npm install
   cd ..
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system (default port 27017)

5. **Run the application**
   
   **Backend server (Terminal 1):**
   ```bash
   npm start
   # Server runs on http://localhost:5000
   ```
   
   **Frontend server (Terminal 2):**
   ```bash
   cd discussion-board
   npm start
   # React app runs on http://localhost:3001
   ```

## 🎨 Tyler, The Creator Theme

The application features a custom design inspired by Tyler, The Creator's aesthetic:
- **Primary Color:** #015a2c (Tyler's signature green)
- **Album Showcase:** Featured albums (IGOR, Flower Boy, CALL ME IF YOU GET LOST)
- **Typography:** Modern, clean fonts matching Tyler's style
- **Layout:** Responsive three-column design showcasing Tyler's discography

## 📱 Responsive Design

- Mobile-first approach with working hamburger menu
- Bootstrap grid system
- Responsive album cards and discussion layout
- Optimized for all device sizes

## 🗂️ Project Structure

```
tyler-discussion-board/
├── server.js                 # Express server setup
├── package.json              # Backend dependencies
├── models/                   # MongoDB models
│   ├── User.js
│   ├── Post.js
│   └── Discussion.js
├── routes/                   # API routes
│   ├── auth.js
│   └── discussions.js
├── middleware/               # Custom middleware
│   └── auth.js
├── discussion-board/         # React frontend
│   ├── src/
│   │   ├── App.js           # Main React component with Tyler branding
│   │   ├── App.css          # Tyler-themed styles (#015a2c)
│   │   └── pages/           # React components
│   └── public/
└── README.md
```

## 🎵 Featured Albums

The homepage showcases Tyler, The Creator's discography:
- **IGOR** - Grammy-winning masterpiece
- **Flower Boy** - Critically acclaimed album  
- **CALL ME IF YOU GET LOST** - Latest creative venture

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🎯 Future Enhancements

- [ ] Real-time messaging with Socket.io
- [ ] User profiles with avatar uploads
- [ ] Discussion categories and tags
- [ ] Vote/like system for posts
- [ ] Search functionality
- [ ] Email notifications

## 👨‍💻 Author

**Biraj Giri**
- GitHub: [@Birajgiri](https://github.com/Birajgiri)
- Email: birajgiri21@gmail.com

## 🙏 Acknowledgments

- Tyler, The Creator for the inspiration
- Bootstrap team for the responsive framework
- MongoDB team for the database solution
- React team for the frontend framework

---

**Note:** This project is for educational purposes and is not officially affiliated with Tyler, The Creator.
