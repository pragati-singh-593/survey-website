# Survey Website

A multi-step survey web application built with React.js that allows users to submit their basic information and answer additional questions through an interactive form.

## Live Demo

[View Survey Website](https://survey-website-ps593.netlify.app/)

## Overview

Survey Website is a React-based web application designed to collect user information and survey responses through a structured, multi-step form.

The application guides users through three stages: entering their basic details, answering additional questions, and reviewing their responses before submission. It uses React state management and browser local storage to manage and retain the entered information.

The project demonstrates component-based development, form handling, client-side routing, state management, and browser storage in React.

## Features

- **Multi-Step Form:** Divides the survey into separate stages for a structured user experience.
- **Basic Information Collection:** Collects the user's name, email address, and contact number.
- **Additional Questions:** Collects information about the user's profession, interests, and how they discovered the survey.
- **Custom Responses:** Provides an "Others" option for users who want to enter responses outside the predefined choices.
- **Response Review:** Displays the entered personal information and survey responses before final submission.
- **Form Validation:** Checks that the required fields and survey selections are completed.
- **Data Persistence:** Uses browser local storage to retain entered information across page refreshes.
- **Client-Side Navigation:** Uses React Router to navigate between the different stages of the survey.
- **Confirmation Page:** Displays a thank-you message after the user completes the survey.

## Tech Stack

- **Frontend:** React.js
- **Programming Language:** JavaScript
- **Routing:** React Router DOM
- **Styling:** CSS
- **State Management:** React Hooks (`useState`, `useEffect`)
- **Browser Storage:** Local Storage
- **Development Environment:** Create React App

## Application Workflow

The application follows a three-step survey process:

1. **Basic Information:** Users enter their name, email address, and contact number.
2. **Additional Questions:** Users select their profession, interests, and how they heard about the survey.
3. **Review and Confirmation:** Users review their entered details and responses before proceeding to the thank-you page.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/pragati-singh-593/survey-website.git
   ```

2. Navigate to the project directory:

   ```bash
   cd survey-website
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

5. Open your browser and visit:

   ```text
   http://localhost:3000
   ```

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Runs the application in development mode |
| `npm run build` | Creates an optimized production build |
| `npm test` | Runs the test suite |

## Project Structure

```text
survey-website/
├── public/
├── src/
│   ├── Components/
│   │   ├── About.js
│   │   ├── AdditionalQuestions.js
│   │   ├── BasicInfo.js
│   │   ├── EnteredDetails.js
│   │   └── ThankYouPage.js
│   ├── App.js
│   ├── App.css
│   └── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Future Improvements

- Add backend integration to securely store and manage survey responses.
- Implement stronger validation for email addresses and contact numbers.
- Add the ability to edit responses before final submission.
- Improve accessibility and keyboard navigation.
- Add an administrative dashboard to view collected responses.
- Introduce more question types, such as dropdowns and rating scales.
- Improve the responsive layout for mobile and tablet devices.

## Author

**Pragati Singh**

- GitHub: [pragati-singh-593](https://github.com/pragati-singh-593)
- Project Repository: [survey-website](https://github.com/pragati-singh-593/survey-website)
