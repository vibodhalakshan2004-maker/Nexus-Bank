# 🏦 NexusBank — Core Banking & Bank Management System (Web UI)

A modern, responsive web-based **Bank Management System** interface inspired by the C# WinForms `Bank-Management-System` architecture. Built as a fast, interactive Single-Page Application (SPA) with role-based access for **Bank Administrators** and **Customers**.

🔗 **Live Demo:** [https://your-username.github.io/nexusbank-web-ui/](https://your-username.github.io/nexusbank-web-ui/)  
*(Note: Enable GitHub Pages in your repository settings under **Settings > Pages > Deploy from branch `main`** to activate this live link.)*

---

## 📸 Screenshots

> 💡 *Tip: Create an `images/` folder in your repository, capture screenshots of each view in your browser, and save them with the filenames below.*

| Login & Registration Portal | Admin Dashboard Overview |
| :---: | :---: |
| ![Login Screen](images/login.png) | ![Admin Dashboard](images/admin-dashboard.png) |

| Account Creation & Management | Customer Digital Banking Portal |
| :---: | :---: |
| ![Account Management](images/accounts.png) | ![Customer Dashboard](images/customer-dashboard.png) |

---

## ✨ Key Features

### 🔐 Authentication & Role-Based Access (`Login_Page` & `Sign_Up`)
- **Dual Role Portal:** Separate tailored dashboards and permissions for **Admin / Bank Staff** and **Customers**.
- **Self-Registration:** New users can register online, automatically generating a linked Savings Account for customer profiles.
- **Instant Demo Access:** One-click login buttons for quick testing without manual credential entry.

### 🛡️ Admin Panel (`Admin_Panel`)
- **Executive Dashboard:** Real-time overview of total bank liquidity, active/frozen accounts, registered users, and settled ledger transactions.
- **Account Creation (`Account_Creation`):** Open Savings, Current, or Fixed Deposit accounts with auto-generated account numbers and initial deposit processing.
- **Account Directory & Management (`View Account` & `Update_Account`):** Search and filter customer accounts by Account Number, Name, NIC, or Branch. Edit customer details, toggle account statuses (`Active`, `Frozen`, `Closed`), or remove records.
- **Teller Transactions (`Deposit`):** Execute cash deposits, withdrawals, and inter-account fund transfers with printable transaction receipts.
- **System Users (`Users`):** Monitor all registered administrative staff and online banking customers.

### 💳 Customer Portal (`Customer_Dashboard` & `Customer_Profile`)
- **Digital Account Card:** Visual account summary displaying real-time available balance, account number, and home branch.
- **Fund Transfers & Self-Deposits:** Instant money transfers to any active NexusBank account with automatic balance validation.
- **Mini Statement:** Real-time transaction history showing incoming credits and outgoing debits.
- **Profile & Security Settings:** Update personal contact information and manage the 4-digit security/ATM PIN.

### 🌐 Additional Utilities
- **Multi-Currency Display Toggle:** Switch seamlessly between **LKR (`Rs.`)** and **USD (`$`)** across the entire interface.
- **Client-Side Persistence:** Uses browser `localStorage` to retain created accounts, users, and transaction history across page reloads, complete with a **Reset DB** button to restore default sample data.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (ES6+)
- **Styling:** Tailwind CSS (via CDN), Custom CSS animations
- **Icons & Typography:** Font Awesome 6, Google Fonts (`Inter`)
- **Storage:** Browser `localStorage` (JSON-based state persistence)

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/nexusbank-web-ui.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd nexusbank-web-ui
   ```
3. **Run the application:**
   - Simply open `index.html` in any modern web browser (Chrome, Edge, Firefox, Brave), **or**
   - Use the **Live Server** extension in VS Code for local development.

---

## 🧪 Demo Credentials

You can use the **Instant Demo Access** buttons on the login screen, or sign in manually with the pre-seeded accounts:

| Role | Email / Username | Password | Linked Account |
| :--- | :--- | :--- | :--- |
| **Bank Admin** | `admin@nexusbank.lk` | *(any password)* | Staff Access |
| **Customer** | `kasun@mail.com` | *(any password)* | `1001004501` |
| **Customer** | `nimali.j@mail.com` | *(any password)* | `1001004502` |

---

## 📁 Project Structure

```text
nexusbank-web-ui/
├── images/                 # Screenshots for README documentation
│   ├── login.png
│   ├── admin-dashboard.png
│   ├── accounts.png
│   └── customer-dashboard.png
├── index.html              # Complete single-file application (UI, Styles, and State Logic)
└── README.md               # Project documentation
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).