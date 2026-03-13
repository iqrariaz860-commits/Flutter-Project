# Lost & Found App 📱

A robust Flutter-based mobile application integrated with Firebase to help the community report and recover lost belongings in real-time.

 🔥 Firebase Integration
 Firebase Authentication:Secure user sign-in and registration system.
 Cloud Firestore:Real-time NoSQL database to store and sync lost/found item reports (Title, Description, Location, and Contact).
 Firebase Storage: (Optional/Planned) To host images of the reported items for better identification.

🚀 Features
Real-time Reports:Submit lost or found items and see them appear instantly on the dashboard.
Contact Integration: Includes WhatsApp numbers for direct communication between owners and finders.
Location Tagging: Reports include specific city/area details (e.g., Islamabad, Pakistan).
Claim System: Ability to remove or mark items as resolved once claimed.
User Accounts: Personalized access to manage your own posted reports.

 🛠️ Tech Stack
Frontend:Flutter & Dart
Backend/Database: Firebase (Firestore & Auth)
UI Components:Material 3 Design

 📂 Project Structure
  `lib/models/`: Data models for Lost/Found items.
  `lib/services/`: Firebase Firestore and Auth logic.
  `lib/screens/`: 
    * `login_screen.dart`: Firebase Auth implementation.
    * `home_screen.dart`: Real-time stream of items from Firestore.
    * `report_screen.dart`: Form to push data to the database.

⚙️ Setup Instructions
1. Clone the repository.
2. Run `flutter pub get`.
3. Ensure you have your `google-services.json` (Android) or `GoogleService-Info.plist` (iOS) in the correct directories.
4. Run `flutter run`.
