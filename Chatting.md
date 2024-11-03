<h2>Chatting Module Documentation</h2>

<h3>Overview</h3>
<p>The chatting module provides functionalities for user-to-user messaging within the platform. This includes saving messages, viewing chat participants, fetching messages, and deleting messages. This module is designed to support asynchronous communication between users, with features for retrieving user details and the history of messages exchanged.</p>

<hr>

<h3>Function: <code>viewUserOFItem</code></h3>
<h4>Purpose</h4>
<p>This function retrieves details about the user associated with a specific rental item. This can be helpful to identify the renter and the item they are interested in.</p>

<h4>Endpoint</h4>
<p><strong>POST</strong> <code>/message/user/:itemId</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Item ID</strong>: Retrieves the <code>id</code> of the item from the URL parameters.</li>
  <li><strong>Database Query</strong>: Queries the database to retrieve details of the user associated with the specified item.</li>
  <li><strong>Response</strong>: Returns user and item information or an error if the item or user is not found.</li>
</ol>

<hr>

<h3>Function: <code>saveMsg</code></h3>
<h4>Purpose</h4>
<p>Saves a new message between two users.</p>

<h4>Endpoint</h4>
<p><strong>POST</strong> <code>/message/newMessage</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Message Details</strong>: Retrieves details such as sender, recipient, and message content from the request body.</li>
  <li><strong>Save to Database</strong>: Inserts the message record into the <code>Message</code> table, along with a timestamp.</li>
  <li><strong>Response</strong>: Returns a success message upon successful insertion, or an error if the message could not be saved.</li>
</ol>

<hr>

<h3>Function: <code>viewAllUser</code></h3>
<h4>Purpose</h4>
<p>Fetches information about all users for listing or selection purposes.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/message/AllUser</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Database Query</strong>: Retrieves a list of all users.</li>
  <li><strong>Response</strong>: Returns the list of users or an error if the data cannot be fetched.</li>
</ol>

<hr>

<h3>Function: <code>userDetailsChat</code></h3>
<h4>Purpose</h4>
<p>Retrieves details of a specific user who is currently engaged in a chat.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/message/userDetails/:userId</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract User ID</strong>: Gets the <code>userId</code> from the URL parameters.</li>
  <li><strong>Database Query</strong>: Queries the database for details about the specified user.</li>
  <li><strong>Response</strong>: Returns user details or an error if the user does not exist.</li>
</ol>

<hr>

<h3>Function: <code>fetchMsg</code></h3>
<h4>Purpose</h4>
<p>Fetches the history of messages between a sender and recipient, regardless of the order.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/message/:senderId/:recepientId</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Sender and Recipient IDs</strong>: Retrieves <code>senderId</code> and <code>recepientId</code> from the URL parameters.</li>
  <li><strong>Database Query</strong>: Searches the <code>Message</code> table for messages exchanged between the specified sender and recipient.</li>
  <li><strong>Response</strong>: Returns the message history or an error if no messages are found.</li>
</ol>

<hr>

<h3>Function: <code>deleteMessages</code></h3>
<h4>Purpose</h4>
<p>Deletes a specific message based on <code>message_id</code>.</p>

<h4>Endpoint</h4>
<p><strong>DELETE</strong> <code>/message/:message_id</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Message ID</strong>: Retrieves the <code>message_id</code> from the URL.</li>
  <li><strong>Authorization Check</strong>: Ensures that only the sender or an admin has the right to delete the message.</li>
  <li><strong>Delete Message</strong>: Removes the message from the database if authorized.</li>
  <li><strong>Response</strong>: Returns a success message if deleted or an error if the deletion fails.</li>
</ol>

<hr>

<h3>Example Request for <code>saveMsg</code></h3>
<pre>
POST /message/newMessage
Content-Type: application/json

{
  "sender_id": 3,
  "receiver_id":1,
  "rental_id": 11,
  "messageType": "text",
  "content": "Hello, how are you?"
}
</pre>


<hr>

<h1>📱 Flutter Chat App</h1>

<h2>Overview</h2>
<p>This Flutter chat app provides a streamlined user interface for real-time communication. It includes functionalities like sending and receiving messages, deleting messages, and viewing user details. The app leverages <code>http</code> for API requests to interact with the backend and <code>FutureBuilder</code> to handle asynchronous data fetching.</p>

<h2>Features</h2>
<ul>
    <li><strong>User List</strong>: Display a list of available users to chat with.</li>
    <li><strong>Real-time Messaging</strong>: Send and receive text messages between users.</li>
    <li><strong>User Details</strong>: View detailed user information.</li>
    <li><strong>Delete Messages</strong>: Remove messages from the chat view.</li>
</ul>

<h2>Project Structure</h2>
<pre>
lib/
├── main.dart                 # Entry point of the app
├── controller/
│   └── controller.dart       # Handles data fetching from the backend
├── view/
│   ├── home.dart             # User List Screen
│   └── chatscreen.dart       # Chat screen with messaging functionalities
└── ApiService.dart           # Contains API functions to interact with backend
</pre>

<h2>Installation</h2>
<ol>
    <li><strong>Clone the Repository</strong>:
        <pre><code>git clone https://github.com/leenfhd/rentItOut-/frontend.git
cd frontend/lib</code></pre>
    </li>
    <li><strong>Install Dependencies</strong>:
        <p>Run the following command in the project root to install dependencies:</p>
        <pre><code>flutter pub get</code></pre>
    </li>
    <li><strong>Run the App</strong>:
        <p>Start the app using the following command:</p>
        <pre><code>flutter run</code></pre>
    </li>
</ol>

<h2>Code Walkthrough</h2>

<h3>Main File (<code>main.dart</code>)</h3>
<p>The <code>main.dart</code> file initializes the app with <code>MyApp</code>, which sets up the <code>MaterialApp</code> theme and defines <code>Home</code> as the initial screen.</p>

<h3>API Service (<code>ApiService.dart</code>)</h3>
<p><code>ApiService</code> class contains HTTP methods to interact with the backend:</p>
<ul>
    <li><strong><code>sendMessage</code></strong>: Sends a new message.</li>
    <li><strong><code>fetchMessages</code></strong>: Retrieves messages between a sender and recipient.</li>
    <li><strong><code>fetchAllUsers</code></strong>: Fetches a list of all users.</li>
    <li><strong><code>fetchUserDetails</code></strong>: Gets detailed information for a specific user.</li>
    <li><strong><code>deleteMessage</code></strong>: Deletes a message by ID.</li>
</ul>

<h3>Home Screen (<code>home.dart</code>)</h3>
<p>Displays a list of users with the following capabilities:</p>
<ul>
    <li>Tapping a user navigates to the <code>ChatScreen</code>.</li>
    <li>Viewing user information by tapping the account icon in the app bar.</li>
</ul>

<h3>Chat Screen (<code>chatscreen.dart</code>)</h3>
<p>Facilitates messaging between users:</p>
<ul>
    <li><strong><code>loadMessages</code></strong>: Loads previous messages with a user.</li>
    <li><strong><code>sendMessage</code></strong>: Sends a new message.</li>
    <li><strong><code>deleteMessage</code></strong>: Deletes a selected message from the conversation.</li>
</ul>

<h2>Screenshots</h2>
<p><em>screenshots of the home screen, user details, and chat screen.</em></p>


<table>
  <tr>
    <td>
      <h4>Home Screen</h4>
      <img src="https://github.com/leenfhd/rentItOut-/raw/main/UserList.png" alt="Home Screen" height="500" width="300">
    </td>
    <td>
      <h4>User Details</h4>
      <img src="https://github.com/leenfhd/rentItOut-/raw/main/Info.png" alt="User Details" height="500" width="300">
    </td>
    <td>
      <h4>Chat Screen</h4>
      <img src="https://github.com/leenfhd/rentItOut-/raw/main/ChatScreen.png" alt="Chat Screen" height="500" width="300">
    </td>
  </tr>
</table>



<h2>Future Enhancements</h2>
<ul>
    <li><strong>Real-time Updates</strong>: Integrate WebSocket for live message updates.</li>
</ul>



