<h2>External API Documentation</h2>

<h3>Device Location API</h3>

<h4>Purpose</h4>
<p>This API retrieves the geographic location of a device based on its IP address, providing key information such as city, region, country, coordinates, and timezone.</p>

<h4>Endpoint</h4>
<pre><code>https://ipinfo.io/json</code></pre>

<h4>Authentication</h4>
<p>An API key is required to access this API.</p>
<ul>
  <li><strong>Header</strong>: Add the API key in the <code>Authorization</code> header or as a URL parameter (depending on the specific requirements of the API).</li>
</ul>

<h4>Request Format</h4>
<p>The API is accessed via a <code>GET</code> request:</p>
<pre><code>GET https://ipinfo.io/json?token=YOUR_API_KEY</code></pre>
<p>Replace <code>YOUR_API_KEY</code> with your actual API key.</p>

<h4>Response</h4>
<p>The response is a JSON object with location details, including:</p>
<ul>
  <li><code>ip</code>: The IP address of the device.</li>
  <li><code>city</code>: The city where the device is located.</li>
  <li><code>region</code>: The region or state.</li>
  <li><code>country</code>: The country code (e.g., "US").</li>
  <li><code>loc</code>: The latitude and longitude coordinates.</li>
  <li><code>timezone</code>: The time zone of the device's location.</li>
</ul>

<hr>

<h3>Stripe API</h3>

<h4>Purpose</h4>
<p>The Stripe API enables payment processing on the platform, including customer management, subscriptions, and other financial transactions.</p>

<h4>Endpoint</h4>
<pre><code>https://api.stripe.com</code></pre>

<h4>Authentication</h4>
<p>Stripe requires a Secret API Key for authentication. This key should be included in the <code>Authorization</code> header for secure server-to-server requests.</p>
<ul>
  <li><strong>Header</strong>: Pass the API key in the <code>Authorization</code> header using the <code>Bearer</code> token format.</li>
</ul>
<p>Example:</p>
<pre><code>Authorization: Bearer YOUR_SECRET_API_KEY</code></pre>

<h4>Request Format</h4>
<p>Stripe API uses a RESTful architecture, typically accessed via <code>POST</code> requests for creating payments or customers, and <code>GET</code> requests for retrieving information.</p>

<h4>Example Requests</h4>

<ol>
  <li><strong>Creating a Payment Intent</strong><br>
    <p>Endpoint: <code>https://api.stripe.com/v1/payment_intents</code></p>
    <pre><code>POST https://api.stripe.com/v1/payment_intents
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer YOUR_SECRET_API_KEY</code></pre>
  </li>

  <li><strong>Retrieving a Customer</strong><br>
    <p>Endpoint: <code>https://api.stripe.com/v1/customers/{CUSTOMER_ID}</code></p>
    <pre><code>GET https://api.stripe.com/v1/customers/{CUSTOMER_ID}
Authorization: Bearer YOUR_SECRET_API_KEY</code></pre>
  </li>
</ol>

<h4>Response</h4>
<p>Stripe API responses are returned in JSON format, with details depending on the specific endpoint used. Common fields include:</p>
<ul>
  <li><code>id</code>: Unique identifier for the Stripe object (e.g., customer, payment).</li>
  <li><code>status</code>: Status of the request (e.g., <code>succeeded</code> for a completed payment).</li>
  <li><code>amount</code>: Payment amount in cents or the smallest currency unit.</li>
  <li><code>currency</code>: The currency used in the transaction (e.g., <code>usd</code>).</li>
  <li><code>customer</code>: Customer ID associated with a transaction or payment method.</li>
</ul>

<hr>

<h3>ZegoCloud API</h3>

<h4>Purpose</h4>
<p>The Zego API generates an authentication token for a user to securely access channels. The token is required for initializing Zego SDK sessions.</p>

<h4>Endpoint</h4>
<pre><code>http://localhost:8080/rentItOut/vedio/start-call/</code></pre>

<h4>Authentication</h4>
<p>The token generation requires the user's unique ID and the channel ID they wish to join.</p>

<h4>Request Format</h4>
<p>Generate a token using the Zego SDK:</p>
<pre><code>zego.getToken("userID", "channelID");</code></pre>
<p>Replace <code>userID</code> and <code>channelID</code> with appropriate values.</p>

<h4>Response</h4>
<p>The response is a Token encrypted authentication details:</p>
<ul>
  <li><code>token</code>: A signed JWT with encoded information including user ID, channel ID, and expiration timestamp.</li>
</ul>

<h4>Example Token</h4>
<pre><code>{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySUQiOiIxMjM0NTYiLCJjaGFubmVsSUQiOiJtZWV0aW5nUm9vbTEiLCJleHAiOjE2ODY3MzkyMDB9.Ds8FbN_-GXIMVpBo5Zjd09_g7vFLtqMe5AUpGnZ7hBc"
}</code></pre>


<h4>Frontend Implementation</h4>
<p>I also built the frontend interface to initialize Zego SDK sessions and authenticate users with generated tokens. This interface allows users to easily join or create channels, with the token generation handled in the background for a seamless experience.</p>
