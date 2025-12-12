📌 Group-Split
Smart Group Expense Splitter
Group-Split is a full-stack web application that helps you split expenses among friends, roommates, or travel groups easily and fairly. It’s built with a modern tech stack including React, TypeScript, and Node.js, allowing for a fast and type-safe development experience. GitHub
________________________________________
🚀 Features
✔ Create & join groups of people
✔ Add shared expenses with payer and amount
✔ Automatically split costs among group members
✔ Display balances showing who owes whom
✔ Modern frontend UI using React + TypeScript
✔ Backend API with Node.js
✔ Built with scalability and real-world usage in mind GitHub
(Adjust feature list if you add more, e.g., custom split types, receipts, auth, history, etc.)
________________________________________
🧠 Technologies Used
Layer	Tech
Frontend	React, TypeScript
Backend	Node.js (Express or similar)
API	RESTful routes
Data	(Database not specified — add if you use Mongo/PostgreSQL)
Tooling	npm/yarn, Git, build tools
(If you are using a database, add details here.)
________________________________________
📁 Folder Structure
group-split/
├── backend/        # Backend API and server files
├── frontend/       # React frontend application
├── .github/        # CI/workflows
├── .gitignore
├── LICENSE
├── README.md
________________________________________
🛠 Installation
Before you begin, make sure you have Node.js and npm or yarn installed.
1. Clone the repo
git clone https://github.com/AyushGokani/group-split.git
cd group-split
________________________________________
2. Setup Backend
cd backend
npm install
# or
yarn install
If your backend uses environment variables (e.g., DB URL, API keys), create a .env file based on .env.example:
cp .env.example .env
# then edit .env with your config
Start backend server:
npm run dev
# or
yarn dev
________________________________________
3. Setup Frontend
cd ../frontend
npm install
# or
yarn install
Start frontend dev server:
npm start
# or
yarn start
The app will now run on http://localhost:3000 by default.
________________________________________
🧪 Testing
(Add this section if you include tests)
Run backend tests:
npm test
Run frontend tests:
npm test
________________________________________
⚙️ Configuration
Environment Variables
List the variables you need (e.g.):
PORT=3001
DATABASE_URL=your_db_url
JWT_SECRET=your_secret_key
(Update with real ones from your project.)
________________________________________
📦 Deployment
To deploy:
1.	Build frontend:
npm run build
2.	Deploy backend and serve static build files (or host separately via platform of choice like Vercel, Heroku, Render, etc.)
________________________________________
🧩 API Endpoints Example
(Sample — update with your actual routes):
Endpoint	Method	Description
/api/groups	GET	List user’s groups
/api/groups	POST	Create new group
/api/expenses	POST	Add a new expense
/api/settle	POST	Calculate who owes whom
(Replace with your real routes.)
________________________________________
🤝 Contributing
Contributions are welcome! To contribute:
1.	Fork the project
2.	Create a feature branch (git checkout -b feature/YourFeature)
3.	Commit your changes (git commit -m "Add feature")
4.	Push (git push origin feature/YourFeature)
5.	Open a Pull Request
________________________________________
📄 License
This project is licensed under the Apache-2.0 License. GitHub
________________________________________
❓Questions or Support
If you have issues or feature ideas, please open an issue on GitHub or reach out to the maintainer


