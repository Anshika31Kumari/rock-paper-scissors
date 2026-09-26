# Rock Paper Scissors 🎮

A simple and interactive **Rock Paper Scissors** game built using HTML, CSS, and JavaScript.

The player chooses Rock, Paper, or Scissors, while the computer randomly selects one of the three choices. The game then determines the winner and keeps track of the scores.

## 🚀 Features

- 🎮 Play Rock, Paper, or Scissors against the computer
- 🤖 Computer makes a random choice
- 🏆 Automatically determines Win, Lose, or Draw
- 📊 Keeps track of the user's and computer's scores
- 🔄 Displays the result after every round
- ✨ Interactive buttons with hover effects
- 🎨 Simple and clean user interface
- 📱 Responsive viewport setup for different screen sizes

## 🛠️ Technologies Used

- **HTML5** – For creating the structure of the game
- **CSS3** – For styling, layout, gradient background, buttons, and hover effects
- **JavaScript** – For game logic, random computer choices, result calculation, and score tracking

## 🎯 How to Play

1. Click on **Rock**, **Paper**, or **Scissors**.
2. The computer randomly selects its choice.
3. The game compares both choices.
4. The result is displayed:
   - **You win!**
   - **You lose!**
   - **It's a draw!**
5. The score is updated automatically.

### Game Rules

- Rock beats Scissors
- Scissors beats Paper
- Paper beats Rock
- Same choices result in a Draw

## ⚙️ How It Works

The JavaScript game logic randomly selects the computer's choice from:

javascript
['rock', 'paper', 'scissors']

The player's choice is compared with the computer's choice to determine the result.

The scores are maintained using JavaScript variables:

let userScore = 0;
let compScore = 0;

The result and scores are dynamically updated on the webpage using DOM manipulation.

## 📂 Project Structure
Rock-Paper-Scissors/
│
├── index.html
├── style.css
└── script.js

## ▶️ How to Run

1. Clone this repository:
git clone https://github.com/your-username/rock-paper-scissors.git

2. Open the project folder.
3. Open index.html in your web browser.
4. Start playing! 🎮

## 🔮 Future Improvements
Add sound effects
Add animations for each move
Add a reset score button
Add difficulty levels
Improve mobile responsiveness
Add game history

## 👩‍💻 Author
Anshika Kumari
