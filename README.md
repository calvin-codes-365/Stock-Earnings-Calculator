This project is simple, interactive Java command-line application tracks daily stock performance by calculating real-time profit or loss per share against an initial buying price. Users enter their starting investment followed by continuous day-by-day closing prices, and the program instantly displays neatly formatted, two-decimal currency outcomes. The loop tracks daily progress indefinitely and terminates cleanly as soon as a negative value is entered.

What I learned from building this project: 

User Input Management: Implementing the Scanner class to read and process keyboard inputs from the command line

Control Flow Loops: Utilizing an infinite while(true) loop to handle ongoing daily updates until a specific condition is met

Conditional Logic: Structuring if-else statements to evaluate multiple conditions (gains, losses, or breaking even)

Loop Termination: Applying the break statement to exit loops dynamically based on specific user entries (negative values)

Data Handling & Presentation

Variable State Management: Tracking changing metrics over time, such as incrementing the day counter on each iteration

Precision Control: Utilizing DecimalFormat to restrict raw double floating-point numbers to two standard decimal places

Resource Management: Properly managing system memory by explicitly calling scan.close() to prevent resource leaks

https://github.com/user-attachments/assets/a55a0245-601e-49f9-a1f9-e93102966ac0

