
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Chat Application</title>

<style>
* {
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #eef2f7;
  margin: 0;
  padding: 25px 12px;
}

.container {
  max-width: 530px;
  margin: auto;
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 3px 12px #ccc;
}

.header {
  background: #2879c7;
  color: white;
  text-align: center;
  padding: 25px 10px;
}

.header h1 {
  margin: 5px;
}

.header p {
  margin-bottom: 5px;
}

.content {
  padding: 18px;
}

label {
  display: block;
  margin-bottom: 6px;
}

select, input {
  width: 100%;
  padding: 13px;
  border: 1px solid #aaa;
  border-radius: 5px;
  font-size: 15px;
  margin-bottom: 12px;
}

#status {
  text-align: center;
  font-size: 14px;
  color: #2879c7;
  overflow-wrap: anywhere;
}

#chatBox {
  height: 330px;
  overflow-y: auto;
  background: #f5f7fb;
  border: 1px solid #ddd;
  padding: 10px;
  margin-bottom: 12px;
}

.message {
  background: #dcecff;
  padding: 10px;
  border-radius: 8px;
  margin-bottom: 10px;
  overflow-wrap: anywhere;
}

.sender {
  font-weight: bold;
  color: #1765a7;
}

button {
  border: none;
  padding: 13px;
  border-radius: 5px;
  color: white;
  background: #2879c7;
  font-size: 15px;
  cursor: pointer;
}

#sendBtn {
  width: 100%;
  margin-bottom: 10px;
}

#clearBtn {
  display: block;
  margin: auto;
  background: #d9534f;
}
</style>
</head>

<body>

<div class="container">

  <div class="header">
    <h1>My Chat Application</h1>
    <p>Real-Time Communication</p>
  </div>

  <div class="content">

    <p id="status">Connecting to Firebase...</p>

    <label>Select User</label>

    <select id="userSelect">
      <option value="Elakkiya">Elakkiya</option>
      <option value="Friend">Friend</option>
    </select>

    <div id="chatBox"></div>

    <input
      type="text"
      id="messageInput"
      placeholder="Type your message..."
    >

    <button id="sendBtn">Send</button>

    <button id="clearBtn">Clear Chat</button>

  </div>
</div>

<script type="module">

import { initializeApp } from
"https://www.gstatic.com/firebasejs/13.5.0/firebase-app.js";

import {
  getDatabase,
  ref,
  push,
  onValue,
  remove
} from
"https://www.gstatic.com/firebasejs/13.5.0/firebase-database.js";

import {
  getAuth,
  signInAnonymously
} from
"https://www.gstatic.com/firebasejs/13.5.0/firebase-auth.js";

// FIREBASE CONFIGURATION

const firebaseConfig = {
  apiKey: "AIzaSyDZoi69b41pE1Ge9g8IEJiBmaMWQ3U5Q",
  authDomain: "my-chat-app-d8f53.firebaseapp.com",
  databaseURL: "https://my-chat-app-d8f53-default-rtdb.firebaseio.com",
  projectId: "my-chat-app-d8f53",
  storageBucket: "my-chat-app-d8f53.firebasestorage.app",
  messagingSenderId: "52927081628",
  appId: "1:52927081628:web:ec6a92d51633bd6f32d159",
  measurementId: "G-LBGXLXL4LR"
};

// INITIALIZE FIREBASE

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);
const auth = getAuth(app);

const messagesRef = ref(db, "messages");

// HTML ELEMENTS

const userSelect = document.getElementById("userSelect");
const messageInput = document.getElementById("messageInput");
const chatBox = document.getElementById("chatBox");
const sendBtn = document.getElementById("sendBtn");
const clearBtn = document.getElementById("clearBtn");
const status = document.getElementById("status");

let currentUser = userSelect.value;
let connected = false;

// USER SELECTION

userSelect.addEventListener("change", () => {
  currentUser = userSelect.value;
});

// FIREBASE AUTHENTICATION

signInAnonymously(auth)
.then(() => {

  connected = true;
  status.textContent = "Connected to Firebase!";

  // RECEIVE MESSAGES AFTER LOGIN

  onValue(messagesRef, (snapshot) => {

    chatBox.innerHTML = "";

    snapshot.forEach((child) => {

      const data = child.val();

      const message = document.createElement("div");
      message.className = "message";

      const sender = document.createElement("span");
      sender.className = "sender";
      sender.textContent = data.sender + ": ";

      const text = document.createElement("span");
      text.textContent = data.text;

      message.appendChild(sender);
      message.appendChild(text);

      chatBox.appendChild(message);

    });

    chatBox.scrollTop = chatBox.scrollHeight;

  }, (error) => {
    status.textContent = "Database Error: " + error.message;
  });

})
.catch((error) => {

  connected = false;
  status.textContent = "Login Error: " + error.message;

});

// SEND MESSAGE

function sendMessage() {

  const text = messageInput.value.trim();

  if (text === "") {
    alert("Please enter a message!");
    return;
  }

  if (!connected) {
    alert("Firebase connection is not ready!");
    return;
  }

  push(messagesRef, {
    sender: currentUser,
    text: text,
    time: Date.now()
  })
  .then(() => {
    messageInput.value = "";
  })
  .catch((error) => {
    status.textContent = "Send Error: " + error.message;
  });

}

sendBtn.addEventListener("click", sendMessage);

// ENTER KEY

messageInput.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    sendMessage();
  }
});

// CLEAR CHAT

clearBtn.addEventListener("click", () => {

  if (!connected) {
    alert("Firebase is not connected!");
    return;
  }

  if (confirm("Delete all chat messages?")) {

    remove(messagesRef)
    .catch((error) => {
      status.textContent = "Clear Error: " + error.message;
    });

  }

});

</script>

</body>
</html>
