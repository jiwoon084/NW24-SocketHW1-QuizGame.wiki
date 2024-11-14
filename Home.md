Welcome to the NW24-SocketHW1-QuizGame wiki!
Below is a description of NW24-SocketHW1-QuizGame.

1. Requirements
- **< Requirement #1: Server Side >**  
  - Store quiz questions and send them to the client.  
  - Evaluate the client's response and calculate the score.  
  - Send the final score to the client and close the connection.  

- **< Requirement #2: Client Side >**  
  - Connect to the server to participate in the quiz.  
  - Receive questions from the server and submit answers.  
  - Receive feedback and the final score from the server.  

- **< Requirement #3: Protocol Design >**  
  - Message format should follow an ASCII-based command/response structure.  
  - Examples: `QUESTION:`, `Enter Answer:`, `SCORE:` and similar keywords.  

- **< Requirement #4: Configuration File >**  
  - Save the server IP and port number in `server_info.dat` (or `server_info.txt`).  
  - If the file does not exist, use the default values (`localhost` and port `1234`).  

- **< Requirement #5: Multithreading (Optional) >**  
  - Implement the server to handle multiple clients simultaneously.  

2. **Protocol Detailed Explanation**:  
  - **Commands**:  
    - `QUESTION: <question>`: The server sends a question to the client.  
    - `Enter Answer: <answer>`: The client sends an answer to the server.  
    - `Server: CORRECT` or `INCORRECT`: The server sends feedback about the answer to the client.  
    - `The quiz has ended. SCORE: <score>/<total>`: The server sends the final score to the client.  

  - **Message Format**:  
    - Include values (question/answer/score) after the command.  
    - Designed in ASCII format to ensure human readability.  

- **Source Code Submission**:  
  - Use the provided template at the end to submit the source code.  
  - Also submit the source code as a zip file.  

3. Structure
![구조도](https://github.com/user-attachments/assets/d12ff0e8-727e-4822-b380-3985e3344801?raw=true)


