# ⚡ Neo-Match: God-Tier Tic-Tac-Toe

A high-performance, futuristic Tic-Tac-Toe engine featuring a **Quantum Minimax AI**, adaptive difficulty, and a sleek neon UI. Built for the web with pure JavaScript.



## 🚀 Live Demo
**Play it here:** [https://growingsoul-sar.github.io/tictactoe/](https://growingsoul-sar.github.io/tictactoe/)

## ✨ Features
* **🤖 Quantum AI:** Powered by the Minimax algorithm. It's nearly impossible to beat.
* **🏆 Tournament Mode:** Best of 3 match system with a "God Badge" reward.
* **👥 Online Rooms:** Create a room and invite a friend to play live using a six-character code.
* **💬 Feedback:** Send feedback to the developer's private Firestore inbox.
* **🌓 Multiple Themes:** Switch between cyber neon, Matrix, vaporwave, and gold.
* **🔊 Audio Controls:** Toggle the synthesized soundtrack and move sounds.
* **📊 Arcade Record:** Track completed matches, wins, losses, and best win streak on this device.
* **♿ Keyboard Friendly:** Play with accessible board buttons and visible keyboard focus.
* **📱 Responsive:** Optimized for both PiBooks and Mobile devices.

## 🛠️ Tech Stack
* **HTML5 & CSS3** (Custom Animations & 100dvh layouts)
* **JavaScript** (Minimax AI, Web Audio API)
* **GitHub Pages** (Hosting)

## 🕹️ How to Play
1. Enter your name in the Lobby.
2. Select your opponent (Quantum AI or Local Human).
3. Be the first to win 2 rounds to earn your Badge!

## 🔌 Set up online rooms and feedback

The app is hosted as a static site, so online play and feedback need a Firebase project:

1. Create a Firebase project and register a Web app.
2. In Firebase Console, enable **Authentication → Sign-in method → Anonymous** and add `growingsoul-sar.github.io` under **Authentication → Settings → Authorized domains**.
3. Create a **Cloud Firestore** database.
4. Copy the Web app config into `firebase-config.js`, replacing the placeholder values. The web config is public; do not put service-account keys or other private credentials in this file.
5. From a terminal with the Firebase CLI installed, select your project and deploy the included Firestore rules:

   ```sh
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules
   ```

6. Publish the site to GitHub Pages. Create a room and share its code or invite link; the friend opens the link, enters a name, and joins. Test the two players in separate browsers or profiles.

Feedback is saved in the Firebase Console under **Firestore Database → `feedback`**. The app confirms submission only after Firestore accepts the message. Client access to read, edit, or delete feedback is denied by `firestore.rules`; review the inbox from your Firebase project owner account. Firebase does not email or notify you automatically.

Online room codes appear immediately while the app connects. Firebase authentication is warmed in the background, and online moves show immediate local feedback with sound while Firestore syncs them to the other player. The other player's update speed still depends on their connection and the Firestore database's region.

If a player clicks **QUIT** before the match is complete, the other player is notified and returned to the lobby. Closing a tab or losing connection cannot be reliably detected by Firestore alone; that requires a separate presence service.

Player name, theme, audio preference, and arcade record are saved locally in the browser. The record is per device/browser and is not shared between devices or Firebase accounts. Only completed best-of-three matches update the record.

## 🤝 Contributing
Feel free to **fork** this project and add your own features! Pull requests are welcome.