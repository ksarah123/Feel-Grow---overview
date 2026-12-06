# Feel&Grow

Feel&Grow is an Android application designed to support children on the autism spectrum in recognizing emotions and understanding social situations, while providing their families with a supportive community and tools to follow their children's progress.

The application was developed using Flutter and Firebase, and includes AI-powered features for progress summaries and chat moderation.

**Google Play:** [Feel&Grow](https://play.google.com/store/apps/details?id=com.technion.android.feel_and_grow)

---

## Overview

We identified a need for technological tools that help children on the autism spectrum develop emotional recognition and social understanding, alongside a platform that allows their families to connect with other families facing similar everyday challenges.

Feel&Grow addresses both needs through two main parts:

- **Children's section:** An interactive, game-like learning environment with three levels of activities designed to teach children about basic emotions and help them understand simple social situations.
- **Parents' section:** A platform where parents can communicate through a shared chat/forum, follow their children's progress, and receive AI-generated insights and suggestions based on their children's activity in the app.

The application was developed as a team project for the Android Development course at the Technion – Israel Institute of Technology, during the 2025–2026 academic year.

## Screenshots and Demo

Screenshots and demoes are available in the repository.

<img width="405" height="940" alt="image" src="https://github.com/user-attachments/assets/21a3454d-e488-4d00-a94f-22d3d94dcdde" />


<img width="404" height="934" alt="gif" src="https://github.com/user-attachments/assets/856ce2ea-b103-4639-bc66-75980921736d" />



## Key Features

- **Account Management:** Parents or guardians can create an account using an email address and password.
- **Child Profile Customization:** Children can customize their profile picture and virtual companion, change their displayed name, and select an autism support level (1 or 2).
- **Parent Profile:** Parents can manage their personal information, including their name, country, and other profile details.
- **Interactive Learning Activities:** Three difficulty levels of activities help children recognize basic emotions and understand simple social situations. The activities are designed to provide an accessible and engaging learning experience.
- **AI-Powered Progress Evaluation:** Parents can request an AI-generated summary based on their child's completed activities and progress. The summary includes insights into skills the child has practiced and suggestions for further development.
- **AI-Moderated Chat:** The parents' section includes a community chat/forum. Messages are screened by AI before they are posted, helping maintain a safer and more appropriate communication environment.
- **Text-to-Speech Support:** Text throughout the children's activity section can be read aloud, making the activities more accessible to young children who may not yet be able to read independently.
- **Notifications:** Users receive notifications when someone replies to their messages in the chat.
- **Separation Between Parent and Child Sections:** The children's and parents' areas are separated. Access to the parents' section requires entering the account password.

## Technical Architecture

The application is built with Flutter and Dart, with Firebase providing backend services, authentication, and data storage.

### Application

- **Platform:** Android
- **Language:** Dart
- **Framework:** Flutter
- **State Management:** Provider

### Backend and Database

- **Database:** Cloud Firestore, used to store account information, child and parent profiles, activity progress, chat history, and AI-generated summaries.
- **Backend Services:** Firebase Cloud Functions are used for backend operations.
- **Authentication:** Firebase Authentication, supporting email and password registration and email verification.
- **Data Security:** Firebase security rules control access to the database. Authenticated users are restricted to their own data, preventing access to other users' information. Unauthenticated users cannot access application data, apart from the authentication functionality required to sign in.

### AI Integration

The application integrates with the Groq AI service through HTTPS requests.

Two main AI functionalities are implemented:

- **Chat Moderation:** Messages are sent to the AI service for screening before being posted in the parents' chat.
- **Progress Summaries:** The application retrieves the child's activity data from Firebase, organizes it according to the structure expected by the AI service, and sends it for evaluation. The returned summary is then saved in the database and displayed to the parent.

## My Contributions

The project was developed collaboratively in two main phases.

During the first phase, we focused on implementing the children's section, authentication, and several initial activities for testing. During the second phase, we developed the parents' section, including the parent profile, moderated chat, and AI-generated summaries. We also expanded the children's activities and added text-to-speech functionality throughout the activity section, as well as notifications for replies in the chat.

My individual contributions included:

**First Phase – Children's Section**
- Implemented the main screen structure, including the activity-card component and the navigation bar for the three activity levels.
- Implemented the introduction screen for each activity.
- Implemented the screen displaying the child's avatar, including profile navigation, logout functionality, and the option to switch between the parent and child sections.

**Second Phase – AI Integration and Security**
- Implemented the HTTPS communication between the application and the Groq AI service.
- Developed the AI-based chat moderation functionality, designing prompts to screen messages according to the application's moderation requirements.
- Implemented the AI progress-summary functionality: retrieved the child's data from Firebase, organized it according to the structure established for the AI service, and sent it for evaluation.
- Updated the Firebase database with the generated summaries to maintain data consistency across devices.
- Designed and implemented the Firebase security rules, ensuring that users can access only their own data and that unauthenticated users cannot access protected application data.

**Additional Responsibilities**
- Wrote the application's Terms of Service and Privacy Policy and implemented a pop-up displaying them when the application is first opened.
- Managed the application's deployment to Google Play, including creating and setting up its store listing and handling the requirements and documentation involved in publishing the app.

The application was designed and implemented with the assistance of AI agents throughout development.

## Team and Collaboration

Developed collaboratively with:

- [Sondos Taha](https://github.com/SondosAhmedTaha)
- [Keter Al-Nada Wattad](https://github.com/KaterWatted333)
- Ruba Baba

During the first phase, I collaborated with Keter Al-Nada on implementing the main children's activity flow, including the activity overview, introduction screens, and interactive questions.

During the second phase, I focused on the AI integration and related database functionality, while the other team members worked on the remaining features of the parents' section.

## Development and Testing

- **Development Environment:** Visual Studio Code, Flutter, and Android Studio.
- **Testing:** Manual testing was performed by all team members. We tested the application's features using Android emulators through Android Studio, as well as physical devices connected to the development environment.
- **Deployment:** The application was released on Google Play as part of the Technion Android Development course.

## Publication

Feel&Grow is publicly available on Google Play.

**Google Play:** [Feel&Grow](https://play.google.com/store/apps/details?id=com.technion.android.feel_and_grow)

## Technologies Used

- **Languages and Frameworks:** Dart, Flutter
- **Backend and Database:** Firebase, Cloud Firestore, Firebase Cloud Functions
- **Authentication and Security:** Firebase Authentication, Firebase Security Rules
- **AI Integration:** Groq AI service, HTTPS communication
- **Audio and Accessibility:** Flutter TTS, AudioPlayers
- **State Management:** Provider
- **Development Tools:** Visual Studio Code, Android Studio

## Difficulties We Faced

### Designing an App for Children on the Autism Spectrum

One of our main challenges was understanding how to design an application that would be suitable and comfortable for children on the autism spectrum. We had to carefully consider the visual design, animations, and structure of the features presented on the screen. We also needed to decide which types of activities would best support the learning goals of the application.

To address these challenges, we dedicated considerable time to discussions with professionals in the field. Based on their advice, we chose a soft baby-blue color as the main color for the children's section, designed the interface with rounded edges and gentle lines, and aimed for calm visual elements and animations.

We also introduced a virtual companion represented by the child's chosen profile avatar. The avatar accompanies the child throughout the activities and appears after each answer to provide encouragement and positive feedback.

### AI Integration

Another significant challenge was integrating AI functionality into the application. I was responsible for this part of the project.

During development, I encountered compatibility issues with previously used interfaces and methods that were no longer compatible with the newer versions of the functions and packages already used in the application. Identifying the source of these issues required investigation and testing.

Eventually, I implemented the integration using direct HTTPS communication with the AI service, allowing the application to use the required AI functionality without relying on the incompatible interfaces.

## Future Improvements

- **More Detailed Progress Tracking:** Improve the way activity results are stored by recording the number of attempts a child makes in each activity, including the number of correct and incorrect answers. This would allow the application to provide more detailed statistics about the child's progress.
- **Expanded Activity Content:** Increase the number and variety of activities, introduce additional difficulty levels, and consult with professionals to further improve their educational quality and suitability.
- **Enhanced Community Features:** Extend the chat/forum functionality to support polls and questionnaires, making communication between parents easier and more efficient.

---

*This project was developed as part of an academic course at the Technion. The repository contains project documentation and selected visual materials; application source code is not publicly included.*
