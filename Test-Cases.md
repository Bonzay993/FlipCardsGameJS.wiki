### 1. Game Initialization
- **Test Case 1.1:** Ensure the game initializes correctly when the page is loaded.
  - Verify that the hover sound effect is active.
  - Verify that the menu music starts playing automatically.
  - Check that the menu popup appears on page load.
- **Test Case 1.2:** Confirm that all interactive elements (buttons) are clickable and responsive.
- **Test Case 1.3:** Validate that the "Start Game" button initializes the game and hides the menu.

![Example GIF](https://github.com/Bonzay993/FlipCardsGameJS/blob/main/testcases/gifs/game-initialisation.gif)

### 2. Audio Functionality
- **Test Case 2.1:** Verify that the background music plays when toggled on.
- **Test Case 2.2:** Check that clicking the "Music" button toggles the audio state between "On" and "Off".
- **Test Case 2.3:** Ensure that sound effects play correctly when buttons are hovered over or clicked.
- **Test Case 2.4:** Validate that the correct sound effect plays when two cards match or fail to match.

### 3. Game Mechanics
- **Test Case 3.1:** Verify that cards are shuffled and displayed correctly when the game starts.
- **Test Case 3.2:** Test the card flipping mechanism to ensure only two cards can be flipped at a time.
- **Test Case 3.3:** Confirm that the correct actions occur when a match is found (e.g., cards disappear, sound plays).
- **Test Case 3.4:** Check that the game over condition is triggered when the timer runs out.
- **Test Case 3.5:** Validate the correct functionality of the high score system (e.g., updating, storing in local storage).
![Example GIF](https://github.com/Bonzay993/FlipCardsGameJS/blob/main/testcases/gifs/game-mechanics.gif)

### 4. Pop-up Handling
- **Test Case 4.1:** Verify that the initial welcome popup appears correctly.
- **Test Case 4.2:** Confirm that the level one tutorial popup appears and functions correctly.
- **Test Case 4.3:** Ensure that the game over and level complete popups display at the appropriate times.

### 5. Responsive Design
- **Test Case 5.1:** Check that the game layout adjusts correctly on different screen sizes (desktop, tablet, mobile).
- **Test Case 5.2:** Validate that all game elements (e.g., buttons, grid) are usable and visually appropriate on various devices.
![Example GIF](https://github.com/Bonzay993/FlipCardsGameJS/blob/main/testcases/gifs/responsiveness.gif)

### 6. Error Handling
- **Test Case 6.1:** Ensure that the game gracefully handles cases where audio files fail to load.
- **Test Case 6.2:** Verify that no actions can break the game, such as clicking multiple buttons rapidly.
- **Test Case 6.3:** Check for any console errors during gameplay that could indicate issues.

### 7. Timer and Score
- **Test Case 7.1:** Validate the timer starts correctly when the game begins and stops when the game ends.
- **Test Case 7.2:** Confirm the score is accurately calculated and displayed after each match.
- **Test Case 7.3:** Check that the high score is updated and stored properly across game sessions.
