


# 🎯 Number Guessing Game

A simple and fun Python console game where you try to guess a random number between **1 and 100**.  
Each wrong guess reduces your score by 
**10 points**.  
You can quit anytime by entering `q`.

---

## 🚀 How to Run

### 1. Install Python
Make sure you have **Python 3** installed.  
Check by running:

```bash
python --version
````

If you don’t have it, download it from [python.org/downloads](https://www.python.org/downloads/).

---

### 2. Run the Game

Run the script using:

```bash
python main.py
```

Or, if your file name is different (e.g., `guess_game.py`):

```bash
python guess_game.py
```

---

## 🎮 How to Play

1. The program randomly selects a number between **1 and 100**.
2. You enter your guess.
3. The program tells you whether your guess is **too high** or **too low**.
4. Each wrong guess subtracts **10 points** from your score.
5. If you guess correctly, your final score is displayed.
6. You can then choose to **play again** or **exit**.

---

## 🧠 Notes

* Enter `q` or `Q` at any time to quit the game.
* Invalid inputs (non-numeric or out-of-range numbers) are handled gracefully.
* The score never drops below zero.

---

## 🧩 Code Structure

| Function           | Description                                      |
| ------------------ | ------------------------------------------------ |
| `validate_input()` | Validates user input (numeric and within range)  |
| `start_game()`     | Contains the main game logic and loop            |
| `__main__`         | Runs the game when the file is executed directly |

---

## 🌟 Features

✅ Input validation
✅ Scoring system
✅ Quick exit option
✅ Play-again feature without restarting the program

---

## 📷 Example Gameplay

```text
Enter your guess between 1 and 100 (or 'q' to quit): 50
Too low!
Enter your guess between 1 and 100 (or 'q' to quit): 75
Too high!
Enter your guess between 1 and 100 (or 'q' to quit): 63
🎉 You guessed correctly! Your score is: 80
Do you want to play again? (y/n): n
Goodbye!
```


## 🪪 License

This project is open source and free to use for educational or personal purposes.

