# GEMA Application Architecture and User Flow

This document outlines the architectural flow of the GEMA application, from the initial splash screen to the completion of a physical therapy exercise. The application is built using Flutter and leverages the GetX framework for state management and navigation, with Firebase providing backend services.

### Core Components:

*   **Flutter:** The UI toolkit for building the application.
*   **GetX:** A comprehensive framework for state management, dependency injection, and navigation.
*   **Firebase:** Provides authentication (Google Sign-In) and a Firestore database for storing user data.
*   **TensorFlow Lite (MoveNet):** Powers the real-time motion detection for exercises.

### User Flow Breakdown:

The application's flow can be broken down into the following key stages:

1.  **Splash Screen:**
    *   **File:** `lib/app/modules/splash/`
    *   **Purpose:** The initial entry point of the app. It checks the user's authentication state to determine the next screen.

2.  **Authentication:**
    *   **File:** `lib/app/modules/login/`
    *   **Purpose:** If the user is not authenticated, they are directed to the login screen, which uses Firebase for Google Sign-In.

3.  **Home Screen:**
    *   **File:** `lib/app/modules/home/`
    *   **Purpose:** The main dashboard of the app. From here, users can start an exercise session and view their progress.

4.  **Exercise Session:**
    *   **File:** `lib/app/modules/exercise/`
    *   **Purpose:** The core feature of the app. It uses the device's camera and the MoveNet model to track the user's movements in real time.

5.  **Results:**
    *   **File:** `lib/app/modules/result/`
    *   **Purpose:** After completing an exercise, the user is shown a results screen that displays their score and other relevant metrics. This data is then saved to Firebase.

### Visual Flowchart

```mermaid
graph TD
    A[Start] --> B(Splash Screen);
    B --> C{User Authenticated?};
    C -- No --> D[Login Screen];
    D -- Google Sign-In --> E[Firebase Auth];
    E -- Success --> F(Home Screen);
    C -- Yes --> F;
    F -- Start Button --> G(Exercise Screen);
    G -- Uses Camera & TensorFlow Lite --> H(Real-time Motion Tracking);
    H -- Session End --> I(Result Screen);
    I -- Save Progress --> J[Firestore Database];
    J -- Done --> F;
```
