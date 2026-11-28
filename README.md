# Food Allergen Management System API

A modular REST API built with **NestJS**, **TypeORM**, and **MySQL** that helps diners with dietary restrictions identify safe menu options while enabling food business owners to manage establishments, menus, and ingredient allergen disclosures.

## Tech Stack
* **Framework:** NestJS (TypeScript)
* **ORM & Database:** TypeORM + MySQL (`foodallergendb`)
* **Authentication & Security:** Stateless JWT (`JwtAuthGuard`, `BusinessOwnerGuard`), `bcrypt` password hashing, and resource ownership validation
* **Validation:** DTOs with `class-validator`

## Key Features
* **Role-Based Authentication:** Separate registration and login flows for **Customers** and **Business Owners**.
* **Customer Profiles & Allergen Tracking:** Diners can manage their personal profiles (with `currentPassword` verification for sensitive updates/deletions) and maintain a personalized list of allergens.
* **Scoped Business & Menu Management:** Business owners can create, update, and delete their own establishments and menu items (`DECIMAL(10,2)` pricing).
* **Many-to-Many Allergen Tagging:** Composite-key junction tables (`customer_allergen` and `menu_item_allergen`) allow tagging dishes with specific allergens and querying menu items alongside their allergens—and vice versa.

## Project Structure
```text
src/
├── allergen/         # Master allergen list & menu-item cross-references
├── auth/             # JWT strategy, login endpoints & BusinessOwnerGuard
├── business/         # Food establishment CRUD scoped by owner_id
├── business-owner/   # Merchant account management
├── customer/         # Diner profiles & personal allergen tracking
└── menu-item/        # Menu item CRUD & allergen tagging

## Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
* **Node.js** (v18 or higher) & **npm**
* **MySQL Server** (local instance via XAMPP, Laragon, or MySQL Workbench)

---

### 1. Clone the Repository & Install Dependencies
```bash
git clone [https://github.com/your-username/food-allergen.git](https://github.com/your-username/food-allergen.git)
cd food-allergen
npm install
```

---

### 2. Database Setup
1. Start your local **MySQL** server.
2. Create an empty database named `foodallergendb`:
   ```sql
   CREATE DATABASE foodallergendb;
   ```
   *(TypeORM will automatically generate the required tables and foreign key relations when the server starts.)*

---

### 3. Configure Environment Variables
Create a `.env` file in the root directory of the project and add the following variables:

```env
# Server Configuration
PORT=3000

# MySQL Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
DB_DATABASE=foodallergendb

# JWT Authentication
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=1d
```

---

### 4. Run the Application

**Development mode (with hot-reload):**
```bash
npm run start:dev
```

**Production mode:**
```bash
npm run build
npm run start:prod
```

Once running, the API will be accessible at:
```text
http://localhost:3000
```

Test and have fun! Toodles 🫧
