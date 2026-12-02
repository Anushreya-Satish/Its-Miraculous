# 🐾 The-Miraculous-Rush

A browser-based action game built with JavaScript, **p5.js**, and **p5.play**. Join Cat Noir on a mission across Paris to collect power-up cheese, dodge evil Akumas, and survive!

🔗 **[Play the Live Demo](https://anushreya-satish.github.io/Its-Miraculous/)**

## 🎮 Gameplay & Controls
* **Arrow Keys:** Navigate Cat Noir across the city.
* **Objective:** Collect as much Camembert cheese as you can to gain power and advance through dynamic background stages.
* **Danger:** Avoid touching the Akumas! If you get caught, you'll be akumatized and transformed into **Cat Blanc**.

## ✨ Key Features
* **Dynamic Stage Progression:** Backgrounds and environments shift as your cheese score increases.
* **State-Based Gameplay:** Smooth transition between the active `play` state and the `end` state (complete with character transformations and sound handling).
* **Score Tracking:** Real-time tracking of survival distance and cheese collected.

## 🛠️ Built With
* **p5.js & p5.play** – Canvas rendering, sprite management, and keyboard/touch input handling.
* **JavaScript** – Game loop logic, conditional state machines, and collision detection (`isTouching`).
* **Firebase Realtime Database** – Backend connectivity for data syncing.
