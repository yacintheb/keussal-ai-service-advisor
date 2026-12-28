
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
- GitHub Pages

The project does not use a database.

### 3. What I Tested

- Open the website in Chrome: Passed
- Display the AI Connect chat: Passed
- Open the chat window: Passed
- Connect AI Wallet: Passed
- Connect Gemini: Passed
- Send a question and get an AI response: Passed
- Use the chat after updating the website: Passed
- Publish the website with GitHub Pages: Passed
- Open the public website: Passed
- Use Gemini through AI Wallet on the public website: Passed
- Get an AI response without AI Wallet or a connected account: Not successful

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

### 6. Public Website Test

After publishing the project on GitHub Pages, I opened the public website.

Website:
https://yacintheb.github.io/keussal-ai-service-advisor/

I tested the following:

- Open the public website: Passed
- Display the automotive FAQ: Passed
- Open AI Connect: Passed
- Authorize AI Wallet for the website: Passed
- Connect Gemini: Passed
- Ask a question in English: Passed
- Receive an AI response: Passed

My test question was:

"What should I check before a long car trip?"

Gemini returned a checklist with advice about tires, fluids, brakes, lights, battery, and other safety checks.

The response was in English and included safety recommendations.

### 7. Test Without AI Wallet

I also tested the public website without AI Wallet or a connected AI account.

My test question was:

"What can cause a car battery to drain overnight?"

The question appeared in the chat, but I did not receive an AI response.

The chat displayed options to install AI Wallet or sign in with OpenRouter.

Result: Not successful without an AI connection.

I decided to keep the current integration because the assistant works with AI Wallet and Gemini.

### 8. What Works

- The website displays six automotive FAQ articles.
- AI Connect opens correctly.
- Gemini answers automotive questions.
- The assistant can answer in different languages.
- The assistant gives general advice and recommends professional help when needed.
- The public website works with Gemini through AI Wallet.

### 9. Current Limitations

- The FAQ articles are not directly connected to the AI assistant.
- Users may need AI Wallet and a supported AI account.
- I did not get an AI response during my test without an AI connection.
- The assistant cannot confirm the exact cause of a car problem.
- I have not tested the website on different browsers and devices.

### 10. What I Learned

This project helped me understand how to add AI Connect to a simple website.

I also learned how to test an integration, investigate a connection problem, and document the steps I followed.

I tested the project locally and online.

This experience helped me practice skills that are useful for technical support.
