<h1>ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game</h1> 
<h3>Name:  SAKTHI SABARISH P       </h3>
<h3>Register Number: 212225040360           </h3>
<H3>Aim:</H3>
<p>
Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game
</p>
<h1>GOALS of Alpha-Beta Pruning in MiniMax Search Algorithm</h1>

<h3>Improve the decision-making efficiency of the computer player by reducing the number of evaluated nodes in the game tree.</h3>
<h3>Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning and the Minimax algorithm with Python Code.</h3>
<h1>IMPLEMENTATION</h1>

The project involves developing a Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning with the Minimax algorithm. Using this algorithm, the computer player analyzes the game state, evaluates possible moves, and selects the optimal action based on the anticipated outcomes.

<h1>The Minimax algorithm</h1>

recursively evaluates all possible moves and their potential outcomes, creating a game tree.

<h1>Alpha-Beta pruning</h1>

Alpha–Beta (𝛼−𝛽) algorithm is actually an improved minimax using a heuristic. It stops evaluating a move when it makes sure that it’s worse than a previously examined move. Such moves need not to be evaluated further.

When added to a simple minimax algorithm, it gives the same output but cuts off certain branches that can’t possibly affect the final decision — dramatically improving the performance
<hr>
<h2>Sample Input and Output:</h2>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8d5e329a-9aff-41a6-bcf0-46efa10e1b92)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/438b242d-54ba-443e-b040-a936e6ae3b55)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/99a33390-fa11-4ade-a19f-e93bcd7aaec9)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/440797bd-53cb-49c1-b18d-89776864c3e7)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/81575a16-26b2-46f1-a8ac-27c9ed0a0fe5)

## Program:

```
# Alpha-Beta Pruning of Minimax Algorithm
# Tic-Tac-Toe Game

def print_board(board):
    for i in range(0, 9, 3):
        print(" | ".join(board[i:i+3]))
        if i < 6:
            print("---------")

def check_winner(board):
    win_positions = [
        (0, 1, 2), (3, 4, 5), (6, 7, 8),
        (0, 3, 6), (1, 4, 7), (2, 5, 8),
        (0, 4, 8), (2, 4, 6)
    ]

    for a, b, c in win_positions:
        if board[a] == board[b] == board[c] and board[a] != " ":
            return board[a]

    return None

def minimax(board, is_maximizing, alpha, beta):
    winner = check_winner(board)

    if winner == "X":
        return 10
    elif winner == "O":
        return -10
    elif " " not in board:
        return 0

    if is_maximizing:
        best_score = -float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "X"

                score = minimax(
                    board, False, alpha, beta
                )

                board[i] = " "

                best_score = max(best_score, score)
                alpha = max(alpha, best_score)

                if beta <= alpha:
                    break

        return best_score

    else:
        best_score = float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "O"

                score = minimax(
                    board, True, alpha, beta
                )

                board[i] = " "

                best_score = min(best_score, score)
                beta = min(beta, best_score)

                if beta <= alpha:
                    break

        return best_score

def find_best_move(board):
    best_score = -float("inf")
    best_move = -1

    alpha = -float("inf")
    beta = float("inf")

    for i in range(9):
        if board[i] == " ":
            board[i] = "X"

            score = minimax(
                board, False, alpha, beta
            )

            board[i] = " "

            if score > best_score:
                best_score = score
                best_move = i

            alpha = max(alpha, best_score)

    return best_move

# Main program
board = [" "] * 9

print("TIC-TAC-TOE GAME")
print("Positions are numbered from 1 to 9.")

print_board([str(i) for i in range(1, 10)])

while True:
    try:
        move = int(input("Enter your move (O) (1-9): ")) - 1

        if move < 0 or move > 8 or board[move] != " ":
            print("Invalid move! Try again.")
            continue

        board[move] = "O"

        print("\nCurrent Board:")
        print_board(board)

        if check_winner(board) == "O":
            print("You win!")
            break

        if " " not in board:
            print("Game Draw!")
            break

        computer_move = find_best_move(board)
        board[computer_move] = "X"

        print("\nComputer's Move (X):")
        print_board(board)

        if check_winner(board) == "X":
            print("Computer wins!")
            break

        if " " not in board:
            print("Game Draw!")
            break

    except ValueError:
        print("Please enter a valid number.")
```

## Output:

```
TIC-TAC-TOE GAME
Positions are numbered from 1 to 9.
1 | 2 | 3
---------
4 | 5 | 6
---------
7 | 8 | 9
Enter your move (O) (1-9): 5

Current Board:
  |   |  
---------
  | O |  
---------
  |   |  

Computer's Move (X):
X |   |  
---------
  | O |  
---------
  |   |  
Enter your move (O) (1-9): 3

Current Board:
X |   | O
---------
  | O |  
---------
  |   |  

Computer's Move (X):
X |   | O
---------
  | O |  
---------
X |   |  
Enter your move (O) (1-9): 4

Current Board:
X |   | O
---------
O | O |  
---------
X |   |  

Computer's Move (X):
X |   | O
---------
O | O | X
---------
X |   |  
Enter your move (O) (1-9): 8

Current Board:
X |   | O
---------
O | O | X
---------
X | O |  

Computer's Move (X):
X | X | O
---------
O | O | X
---------
X | O |  
Enter your move (O) (1-9): 9

Current Board:
X | X | O
---------
O | O | X
---------
X | O | O
Game Draw!

```
## RESULT:
Thus, the Alpha-Beta pruning of the Minimax Search Algorithm was successfully implemented in Python for a Tic-Tac-Toe game. The algorithm efficiently evaluated possible moves and selected optimal moves by pruning unnecessary branches of the game tree.
