<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sagarmatha Chat</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, orange, deeppink);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
    }

    #welcome, #chatContainer {
      width: 90%;
      max-width: 500px;
      text-align: center;
      background: rgba(0,0,0,0.3);
      padding: 40px;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.3);
    }

    button {
      margin-top: 20px;
      background: white;
      color: deeppink;
      border: none;
      border-radius: 10px;
      padding: 12px 24px;
      font-size: 16px;
      cursor: pointer;
      font-weight: bold;
    }

    button:hover {
      background: deeppink;
      color: white;
      transition: 0.3s;
    }

    #chatBox {
      width: 100%;
      height: 300px;
      background: rgba(255,255,255,0.1);
      margin-bottom: 10px;
      padding: 10px;
      border-radius: 10px;
      overflow-y: auto;
      text-align: left;
    }

    .message {
      margin: 5px 0;
      padding: 8px 12px;
      border-radius: 15px;
      display: inline-block;
      max-width: 80%;
    }

    .user {
      background: deeppink;
      color: white;
      align-self: flex-end;
    }

    .ai {
      background: white;
      color: deeppink;
      align-self: flex-start;
    }

    #inputContainer {
      display: flex;
      gap: 10px;
    }

    #userInput {
      flex: 1;
      padding: 10px;
      border-radius: 10px;
      border: none;
    }

    #sendBtn {
      background: white;
      color: deeppink;
      border: none;
      border-radius: 10px;
      padding: 10px 20px;
      font-weight: bold;
      cursor: pointer;
    }

    #sendBtn:hover {
      background: deeppink;
      color: white;
      transition: 0.3s;
    }
  </style>
</head>
<body>
  <!-- Welcome screen -->
  <div id="welcome">
    <h1>Welcome to Sagarmatha Chat</h1>
    <p>Click below to get started!</p>
    <button id="startBtn">Get Started</button>
  </div>

  <!-- Chat screen (hidden at start) -->
  <div id="chatContainer" style="display:none; flex-direction: column;">
    <h2>Chat with AI</h2>
    <div id="chatBox"></div>
    <div id="inputContainer">
      <input type="text" id="userInput" placeholder="Type your message..." />
      <button id="sendBtn">Send</button>
    </div>
  </div>

  <script>
    const startBtn = document.getElementById('startBtn');
    const welcome = document.getElementById('welcome');
    const chatContainer = document.getElementById('chatContainer');
    const chatBox = document.getElementById('chatBox');
    const sendBtn = document.getElementById('sendBtn');
    const userInput = document.getElementById('userInput');

    // Show chat interface when Get Started is clicked
    startBtn.addEventListener('click', () => {
      welcome.style.display = 'none';
      chatContainer.style.display = 'flex';
    });

    // Function to add messages to chat
    function addMessage(text, sender) {
      const msgDiv = document.createElement('div');
      msgDiv.classList.add('message', sender);
      msgDiv.textContent = text;
      chatBox.appendChild(msgDiv);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    // Simulate AI response
    function aiResponse(userMsg) {
      addMessage("🤖 Thinking...", "ai");
      setTimeout(() => {
        const lastMsg = chatBox.querySelector('.ai:last-child');
        lastMsg.textContent = "AI says: " + userMsg.split('').reverse().join(''); // Simple AI: reverse message
      }, 1000);
    }

    // Send button click
    sendBtn.addEventListener('click', () => {
      const msg = userInput.value.trim();
      if(msg) {
        addMessage(msg, 'user');
        userInput.value = '';
        aiResponse(msg);
      }
    });

    // Press Enter to send
    userInput.addEventListener('keypress', (e) => {
      if(e.key === 'Enter') sendBtn.click();
    });
  </script>
</body>
</html>