<div align="center">
  <img src="apps/Fitness/public/images/logo.AVIF" alt="FitZone Logo" width="150" />
  
  <h1>FitZone - Ultimate Fitness Companion</h1>

  <p>
    <strong>Transform your body and mind with personalized workouts, meal tracking, and intelligent AI assistance.</strong>
  </p>

  <p>
    <a href="https://angular.io/"><img src="https://img.shields.io/badge/Angular-20-DD0031.svg?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"></a>
    <a href="https://nx.dev/"><img src="https://img.shields.io/badge/Nx-Monorepo-blue.svg?style=for-the-badge&logo=nx&logoColor=white" alt="Nx"></a>
    <a href="https://primeng.org/"><img src="https://img.shields.io/badge/PrimeNG-UI-red.svg?style=for-the-badge&logo=primeng&logoColor=white" alt="PrimeNG"></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
    <a href="https://vercel.com/"><img src="https://img.shields.io/badge/Deployed_on-Vercel-000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"></a>
  </p>

  <h3>
    <a href="https://fitzone-demo.vercel.app">🚀 View Live Demo</a>
  </h3>
</div>

<br />

FitZone is a comprehensive fitness application designed to transform your body and mind. It offers personalized workout plans, meal tracking, and an intelligent AI assistant to guide you through your fitness journey. Built with modern web technologies, FitZone delivers a seamless and responsive experience across all devices.

## � Meet the Team

## 👨‍💻 Our Team

Meet the talented individuals behind the FitZone Platform:

### 🚀 Core Development Team

<div align="start">

| Role                   | Name                 | Phone                              | Mail                                                            | LinkedIn                                                       | CV                                                                                          |
| ---------------------- | -------------------- | ---------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Frontend Developer** | Karim Ashraf Mohamed | [+201007101012](tel:+201007101012) | [karimashraf000@gmail.com](mailto:karimashraf000@gmail.com)     | [LinkedIn](https://www.linkedin.com/in/karimashraf13/)         | [CV](https://drive.google.com/file/d/1CPEJ744MijfzKMkvRfrwrJiH0Ncnud1_/view?usp=drivesdk)   |
| **Frontend Developer** | Reham Gomaa          | [+201091628541](tel:+201091628541) | [rehamgomaa686@gmail.com](mailto:rehamgomaa686@gmail.com)       | [LinkedIn](https://www.linkedin.com/in/reham-gomaa48/)         | [CV](https://drive.google.com/file/d/12YmNmNit3e0VbO8XXmaEm-XF9dnYUMgq/view?usp=drivesdk)   |
| **Frontend Developer** | Maher Samy           | [+201557778612](tel:+201557778612) | [mahersamybalata@gmail.com](mailto:mahersamybalata@gmail.com)   | [LinkedIn](https://www.linkedin.com/in/maher-samy-004734315/)  | [CV](https://drive.google.com/file/d/1aydUSsJ-ZEBjdCvsZ8MYg7BjqB2TWOmd/view?usp=drive_link) |
| **Frontend Developer** | Habiba Ehab          | [+201272691175](tel:+201272691175) | [Habiba.em7@gmail.com](mailto:Habiba.em7@gmail.com)             | [LinkedIn](https://www.linkedin.com/in/habiba-ehab-542876261/) | [CV](https://drive.google.com/file/d/1aydUSsJ-ZEBjdCvsZ8MYg7BjqB2TWOmd/view?usp=drive_link) |
| **Frontend Developer** | Mahmoud Mohamed      | [+201113709071](tel:+201113709071) | [mahmouddessoki33@gmail.com](mailto:mahmouddessoki33@gmail.com) | [LinkedIn](http://linkedin.com/in/mahmoud-dessoki)             | [CV](https://drive.google.com/file/d/1kO1lTEqNkrlMsrmValq1VmTsuMjrpFem/view?usp=drivesdk)   |

</div>

## �🚀 Key Features

-   **AI Chat Bot Assistance**: Get real-time answers to your fitness and nutrition questions from our intelligent bot.
-   **Personalized Workouts**: Access a variety of workout plans tailored to your goals.
-   **Meal Planning**: Track your nutrition and discover healthy meal options.
-   **Secure Authentication**: Fully secure login and registration system using JWT.
-   **User Account Management**: Manage your profile, track progress, and update settings.
-   **Responsive Design**: A beautiful, mobile-first interface optimized for performance.
-   **Multi-Language Support**: (In-Progress) Infrastructure ready for internationalization.

## 🛠 Technology Stack

This project is built using a modern and robust technology stack:

### Frontend

-   **Framework**: [Angular 20](https://angular.io/) - The latest version of the powerful platform.
-   **Monorepo Tooling**: [Nx](https://nx.dev/) - For efficient workspace management.
-   **UI Library**: [PrimeNG](https://primeng.org/) - A rich set of accessible UI components.
-   **State Management**: [NgRx](https://ngrx.io/) - Reactive state management for Angular.
-   **Styling**: SCSS & PrimeFlex.
-   **Build Tool**: [Vite](https://vitejs.dev/) - Next generation frontend tooling.

### Backend & API

-   **API**: Powered by an external RESTful API service.
-   **AI Integration**: Google GenAI integration for the Chat Bot feature.
-   **Authentication**: JWT-based secure authentication flow.

### Architecture

-   **Architecture Pattern**: Modular Angular architecture (Core, Features, Shared).
-   **Server-Side Rendering (SSR)**: Configured for improved SEO and performance.
-   **Deployment**: Optimized for [Vercel](https://vercel.com/) deployment with serverless functions.

## 📂 Project Structure

The project follows a standard Nx Monorepo structure:

```
d:/Fitness-App/
├── api/                # Vercel Serverless Function entry point
├── apps/
│   └── Fitness/        # Main Angular Application
│       ├── src/
│       │   ├── app/
│       │   │   ├── core/       # Singleton services, guards, interceptors
│       │   │   ├── features/   # Business logic (Pages: Auth, ChatBot, Account, etc.)
│       │   │   └── shared/     # Reusable components and pipes
├── packages/           # Shared libraries (UI, Services, Utilities)
└── ...
```

## ⚡ Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

-   [Node.js](https://nodejs.org/) (Version 18 or higher recommended)
-   [npm](https://www.npmjs.com/) or [pnpm](https://pnpm.io/)

### Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd Fitness-App
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    # or
    pnpm install
    ```

### Running the Application

1.  **Start the development server:**

    ```bash
    nx serve Fitness
    ```

2.  **Open in Browser:**
    Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

### Building for Production

To build the project for production optimization:

```bash
nx build Fitness
```

The build artifacts will be stored in the `dist/` directory.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1.  Fork the repository.
2.  Create a new feature branch.
3.  Commit your changes following conventional commits.
4.  Push to the branch and submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
