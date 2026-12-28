
# KEUSSAL AI Service Advisor
## Testing Report

### 1. About the Project

KEUSSAL AI Service Advisor is a small automotive help center that I built using TensorPass AI Connect.

The website has six FAQ articles about common car problems and an AI assistant that helps users understand vehicle issues.

I created this project to learn how AI Connect works and to show my technical support skills.

### 2. Tools I Used

- Windows
- Google Chrome
- Visual Studio Code
- Live Server
- HTML and CSS
- TensorPass AI Connect
- AI Wallet
- Google Gemini

The project does not use a database.

### 3. What I Tested

- Open the website in Chrome: Passed
- Display the AI Connect chat: Passed
- Open the chat window: Passed
- Connect AI Wallet: Passed
- Connect Gemini: Passed
- Send a question and get an AI response: Passed
- Use the chat after updating the website: Passed

### 4. A Problem I Had

At first, the AI Connect chat appeared on my website, but I could not get an AI response.

I was opening my HTML file directly from my computer.

I tried to connect OpenRouter and created an account, but I could not complete the connection.

Then I installed Live Server in VS Code and opened my website using a local address:

http://127.0.0.1:5500

After that, I set up AI Wallet and connected my Gemini account.

I tested the chat again, and it worked.

I cannot confirm exactly what caused the first problem, but these steps helped me get the integration working.

### 5. Language Tests

I wanted the assistant to answer in the same language as the user's question.

I tested four languages:

- English: Passed
- French: Passed
- Italian: Passed
- German: Passed

The assistant answered in the correct language each time.

I also checked that the answers were easy to understand and included safety advice when needed.

### 6. What Works

- The website displays six automotive FAQ articles.
- AI Connect opens correctly.
- Gemini answers automotive questions.
- The assistant can answer in different languages.
- The assistant gives general advice and recommends professional help when needed.

### 7. Current Limitations

- The FAQ articles are not directly connected to the AI assistant.
- Users may need AI Wallet and a supported AI account.
- The assistant cannot confirm the exact cause of a car problem.
- I have not tested the website on different browsers and devices yet.
- I have not tested the public version of the website yet.

### 8. What I Learned

This project helped me understand how to add AI Connect to a simple website.

I also learned how to test an integration, investigate a connection problem, and document the steps I followed.

My next step is to publish the website on GitHub and test it online.

