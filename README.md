# ☕ Café Management System

An efficient, user-friendly desktop application designed for cafes and small restaurants to streamline order management, menu customization, and billing processes. 

---

## 📌 Features

### 👤 User & Admin Authentication
* **Signup & Login:** Secure authentication system for users and administrators.
* **Forgot Password:** Security question-based password recovery functionality.
* **User Verification:** Admin privilege to verify and manage customer accounts.

### 🍔 Menu & Inventory Management
* **Manage Categories:** Add, update, or delete food categories (e.g., Tea, Soup).
* **Manage Products:** Add new food items with specific prices and categories. Edit or delete existing products easily.

### 🧾 Order Placement & Billing
* **Interactive Cart:** Real-time billing calculation with item addition to cart.
* **Invoice Generation:** Automatic receipt and bill generation showing total costs and item details.
* **Order History:** View placed orders and access generated bill details for business tracking.

---

## 🛠️ Tech Stack & Requirements

* **Language:** Java (JDK 8 or above)
* **GUI / IDE:** NetBeans IDE
* **Database:** MySQL
* **Operating System:** Windows 10 or higher
* **Hardware:** Minimum 4GB RAM, Intel Core i3 processor or higher

---

### Database Configuration
1. Open MySQL Workbench / Command Line and create a new database:
   ```sql
   CREATE DATABASE IF NOT EXISTS cafe_db;
   USE cafe_db;
---

## Running the Application
Clone this repository:
git clone [https://github.com/TasnimHaque123/Cafe-Management-System.git](https://github.com/TasnimHaque123/Cafe-Management-System.git)

---
## 👥 Contributors & Acknowledgments

### 🎓 Project Team
| Name  | Department | Institution |
| :---  | :--- | :--- |
| **Tasnim Haque Ankhi** | Computer Science & Engineering | JSTU |
| **Nadia Begum** | Computer Science & Engineering | JSTU |

* **Session:** 2020–21

---

### 👨‍🏫 Supervised By
* **Sujit Roy**  
  *Assistant Professor*, Department of CSE, JSTU  

* **Mohammad Hasan**  
  *Assistant Professor*, Department of CSE, JSTU  

---

## 📄 License & Scope
This project is developed for academic purposes under the B.Sc in CSE degree requirements.

---

## 📊 System Architecture & Workflow

The system segregates administrative operations from normal client requests to ensure secure data management:

```text
               +-----------------------+
               |  Café Management System|
               +-----------+-----------+
                           |
                           v
              [ Username & Password Check ]
                           |
            +--------------+--------------+
            |                             |
         (Valid)                       (Invalid)
            |                             |
            v                             v
   +-----------------+           [ Prompt Retry ]
   |   User/Admin    |
   +--------+--------+
            |
            +---> Connection
            +---> Category & Product Management
            +---> Order Placement & Cart Logic
            +---> Billing & Reporting


---
