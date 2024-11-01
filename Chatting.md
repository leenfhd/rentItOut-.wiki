<h2>Chatting Module Documentation</h2>

<h3>Overview</h3>
<p>The chatting module provides functionalities for user-to-user messaging within the platform. This includes saving messages, viewing chat participants, fetching messages, and deleting messages. This module is designed to support asynchronous communication between users, with features for retrieving user details and the history of messages exchanged.</p>

<hr>

<h3>Function: <code>viewUserOFItem</code></h3>
<h4>Purpose</h4>
<p>This function retrieves details about the user associated with a specific rental item. This can be helpful to identify the renter and the item they are interested in.</p>

<h4>Endpoint</h4>
<p><strong>POST</strong> <code>/api/UserOFItem/:id</code></p>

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
<p><strong>POST</strong> <code>/api/newMessage</code></p>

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
<p><strong>GET</strong> <code>/api/AllUser</code></p>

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
<p><strong>GET</strong> <code>/api/userDetailsChat/:userId</code></p>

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
<p><strong>GET</strong> <code>/api/messages/:senderId/:recepientId</code></p>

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
<p><strong>DELETE</strong> <code>/api/Messages</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Message ID</strong>: Retrieves the <code>message_id</code> from the request body.</li>
  <li><strong>Authorization Check</strong>: Ensures that only the sender or an admin has the right to delete the message.</li>
  <li><strong>Delete Message</strong>: Removes the message from the database if authorized.</li>
  <li><strong>Response</strong>: Returns a success message if deleted or an error if the deletion fails.</li>
</ol>

<hr>

<h3>Frontend Integration</h3>
<p>The frontend for the chat functionality should handle user interactions for messaging, displaying chat histories, and retrieving user details. Future enhancements could include real-time message updates and a notification system. This section can be updated with specific frontend implementation details.</p>

<hr>

<h3>Example Request for <code>saveMsg</code></h3>
<pre>
POST /api/newMessage
Content-Type: application/json

{
  "sender_id": 3,
  "receiver_id":1,
  "rental_id": 11,
  "messageType": "text",
  "content": "Hello, how are you?"
}
</pre>
