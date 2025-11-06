# 🧩 Easytech Solution

**Educational M-Pesa Integration Demo built with Django + React**  
A full-stack web project designed for **Easytech Solution**, showcasing how M-Pesa payments and bundle purchases can be simulated securely for learning and testing purposes.  

---

## 🚀 Overview

Easytech Solution is a **Django (backend)** + **React (frontend)** project created to demonstrate digital payment integration and modern UI/UX practices.  
The project allows users to:
- Simulate bundle purchases (Safaricom, Airtel, Telkom)
- Perform M-Pesa-style payment tests using STK Push (educational sandbox mode)
- Track simulated transactions
- View transaction history
- Experience a real fintech-style interface for educational learning

---

## 🛠️ Tech Stack

| Component | Tech |
|------------|------|
| Frontend | React + Tailwind CSS |
| Backend | Django REST Framework |
| Database | SQLite (for demo) |
| API Integration | M-Pesa Daraja Sandbox (Simulated) |
| Hosting | Render / Netlify |

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/easytech-solution.git
cd easytech-solution
2. Backend Setup (Django)
bash
Copy code
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
3. Frontend Setup (React)
bash
Copy code
cd frontend
npm install
npm start
4. Environment Variables
Create a .env file inside your backend folder and add:

ini
Copy code
MPESA_CONSUMER_KEY=your_key_here
MPESA_CONSUMER_SECRET=your_secret_here
MPESA_SHORTCODE=174379
MPESA_PASSKEY=your_passkey_here
⚠️ Use sandbox/test credentials for educational use only.

💡 Educational Purpose
This system is not a real payment app. It’s meant for:

Learning how M-Pesa API works (Daraja)

Practicing Django + React full-stack development

Understanding payment workflows and security basics

🧠 Future Improvements
Real M-Pesa integration for verified business accounts

Admin dashboard for transaction analytics

Enhanced UI with charts and progress visualization

Authentication and role management

📸 Demo Screenshots
(Add screenshots here once deployed)

👨‍💻 Author
Jerry Ouma Otieno
Cybersecurity Engineer | ICT Technician | Web Developer
🔹 Easytech Solution Founder
📧 easytechhubsolutions@gmail.com
🌐 GitHub

🪙 License
This project is open-source for educational and demonstration purposes under the MIT License.

yaml
Copy code

---

Wanna me to make a ready-to-upload version (with folders and placeholder files for bac
