# Sudoku Game (Java)
A simple interactive Sudoku Game developed using Java Swing. The application displays a 9 × 9 Sudoku board, allows players to select numbers from the bottom panel, and tracks incorrect attempts.
## Project Overview
This project is a desktop-based Sudoku puzzle game built with Java's Swing GUI toolkit. Players fill the empty cells by selecting a number and clicking the required cell. The application checks the selected number against the predefined solution.
## Features
- 9 × 9 Sudoku board.
- Pre-filled clues displayed with a light-gray background.
- Empty cells displayed with a white background.
- Number-selection buttons from 1 to 9.
- Selected number button highlighted in light gray.
- Correct entries are placed in the selected empty cell.
- Incorrect entries increase the error counter.
- Bold borders visually separate the 3 × 3 Sudoku sections.
- Fixed puzzle and solution included in the source code.
## Technologies Used
- Programming Language: Java
- GUI: Java Swing
- Event Handling: Java AWT Event Handling
- Layout Managers: BorderLayout and GridLayout
- IDE: Visual Studio Code (or any Java-compatible IDE)
## Project Structure
Sudoku/
├── Sudoku.java
└── README.md
## Prerequisites
- Java Development Kit (JDK) installed.
- A Java-compatible IDE or terminal.
Check that Java is installed:
java -version
javac -version
### How to Run
1. Download or clone the project.
2. Open the project folder in Visual Studio Code or a terminal.
3. Open the terminal in the folder containing Sudoku.java.
4. Compile the program:
   javac Sudoku.java
5. Run the application:
   java Sudoku
The Sudoku game window will open.
### How to Play
1. Look at the 9 × 9 Sudoku board.
2. Choose a number from the buttons numbered 1 to 9 at the bottom.
3. The selected number button becomes highlighted.
4. Click an empty cell where you want to place that number.
5. If the selected number matches the predefined solution for that cell, it is entered.
6. If it does not match, the error counter increases.
7. Continue filling the empty cells.
Note: The game uses a predefined puzzle and solution. It checks entries against that solution rather than validating Sudoku rules independently.
### How the Program Works
1. Tile Class
The inner Tile class extends JButton. Each tile stores its row (r) and column (c) position on the Sudoku board.
2. Puzzle and Solution
- puzzle[] stores the initial Sudoku puzzle.
- solution[] stores the completed solution.
- A hyphen (-) represents an empty cell.
3. GUI Initialization
The constructor creates the main window and adds three panels:
- Text Panel: Displays the Sudoku title and error count.
- Board Panel: Displays the 9 × 9 Sudoku grid.
- Buttons Panel: Displays number-selection buttons from 1 to 9.
4. setupTiles()
Creates all 81 Sudoku cells, sets their initial values and colors, and adds action listeners to handle cell clicks.
5. setupButtons()
Creates the nine number buttons. When a button is clicked, it becomes the selected number.
6. Error Tracking
The errors variable stores the number of incorrect attempts. The label is updated whenever an incorrect number is selected for a cell.
## Future Enhancements
- Add a success message when the puzzle is completed.
- Add a reset or new-game option.
- Add multiple Sudoku difficulty levels.
- Add a timer to track playing time.
- Validate Sudoku row, column, and 3 × 3 box rules.
- Allow users to erase or change entered numbers.
- Add a score system and hints.
## Conclusion
The Sudoku Game demonstrates the use of Java Swing components, layout managers, and event handling to create an interactive desktop application. It provides a simple way to understand GUI development and button-based user interaction in Java.
###### Project Name: Sudoku Game
###### Language: Java
###### Interface: Java Swing
