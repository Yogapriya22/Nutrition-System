# NutriAssist – Nutrition Assistant App

NutriAssist is a personalized nutrition assistance application developed using the MERN stack. It helps users manage their dietary habits, track meals, monitor nutritional intake, and receive personalized calorie and macronutrient recommendations.

The application aims to make everyday nutrition management easier through meal tracking, personalized targets, recipes, grocery lists, and educational resources.

## 1. Features and Functionality

- **User Authentication:** Secure user registration and login.
- **Personalized Nutrition:** Calculate daily calorie and macronutrient targets based on user profile information.
- **Meal Tracking:** Record and monitor daily food consumption.
- **Dietary Tracking:** Track nutritional intake and eating habits.
- **Recipe Suggestions:** Explore food and healthy recipe options.
- **Grocery Lists:** Organize grocery requirements.
- **Nutrition Education:** Access educational resources about healthy eating.
- **User Profile:** Maintain personal information and nutrition-related details.

## 2. Technologies Used

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Vite

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB
- Mongoose

### Development Tools
- Visual Studio Code
- Git and GitHub
- Code0 (AI-assisted development)

## 3. Application Architecture

NutriAssist follows a three-tier MERN stack architecture.

1. **Presentation Layer:** React.js provides the user interface and handles user interactions.
2. **Application Layer:** Node.js and Express.js handle authentication, business logic, and API requests.
3. **Database Layer:** MongoDB stores user profiles and application data.

### Application Workflow

User → React Frontend → Express/Node.js Backend → MongoDB Database

The backend processes requests and returns responses to the frontend through REST APIs.

## 4. Setup and Installation

### Prerequisites
- Node.js and npm
- MongoDB database
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Yogapriya22/Nutrition-System.git
cd Nutrition-System
```

### Step 2: Install Frontend Dependencies

```bash
cd client
npm install
```

### Step 3: Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the `server` directory and configure the required variables.

Use the following as an example and match the variable names to your backend configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Never upload actual passwords, database credentials, or secret keys to GitHub.

## 5. Running the Application

### Start the Backend

```bash
cd server
npm run dev
```

### Start the Frontend

In another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 6. Screenshots and Demonstration

Add application screenshots to a folder named `screenshots/`.

Suggested screenshots:

- Home page / Landing page
- User registration and login
- User dashboard
- Nutrition tracking page
- Meal logging page
- Recipe and grocery list page

Example:

```markdown
## 6. Screenshots and Demonstration

### Landing Page
![Landing Page](screenshots/01-landing.png)

### Registration Page
![Registration](screenshots/02-register.png)

### Login Page
![Login](screenshots/03-login.png)

### Dashboard
![Dashboard](screenshots/04-dashboard.png)

### Meal Logging
![Meal Logging](screenshots/05-meal-log.png)

### User Profile
![User Profile](screenshots/06-profile.png)
```

A short screen-recorded demonstration can also be added to the repository.

## 7. AI Development Experience – Code0

Code0 was used as an AI-assisted development tool during the development of NutriAssist.

It helped improve the development workflow by providing coding assistance, explaining technical concepts, identifying potential issues, and supporting implementation.

The AI-assisted development experience helped improve productivity, understand unfamiliar code, and make the development process more efficient.

### Specific Tasks Performed Using Code0

1. **Frontend Development:** Used AI assistance to develop and improve React components and user interface elements.
2. **Backend Development:** Used AI assistance when implementing and understanding Express.js routes and backend functionality.
3. **Debugging and Error Resolution:** Used Code0 to analyze errors, understand their causes, and identify possible solutions.
4. **Database Integration:** Used AI assistance to understand MongoDB and Mongoose models and database operations.
5. **Code Explanation and Documentation:** Used Code0 to understand existing code, improve code readability, and prepare project documentation.

## 8. Future Enhancements

- AI-powered personalized meal recommendations.
- More detailed nutritional analysis.
- Improved progress tracking and visualization.
- Integration with external nutrition databases.

## 9. Disclaimer

NutriAssist provides general nutrition information and educational guidance. It is not a substitute for professional medical or dietary advice.

## 10. Author

**Yogapriya Vemula**

GitHub: [Yogapriya22](https://github.com/Yogapriya22)

**Project:** NutriAssist – Nutrition Assistant App  
**Technology:** MERN Stack
