<h2>Review Module Documentation</h2>

<h3>Overview</h3>
<p>The review module manages user and rental reviews, allowing renters to add, view, edit, and delete reviews. This module also includes functionality for searching reviews, checking and sending coupons to users, and updating user ratings based on reviews.</p>

<hr>

<h3>Function: <code>addUserReview</code></h3>
<h4>Purpose</h4>
<p>This function allows a renter to add a new review for another user who rented an item from him.</p>

<h4>Endpoint</h4>
<p><strong>POST</strong> <code>/review/user</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Review Details</strong>: Retrieves the required data from the request body.</li>
  <li><strong>Validation</strong>: Validates that the necessary fields are provided.</li>
  <li><strong>Insert Review Record</strong>: Adds the review to the <code>Review</code> table with relevant details, including the reviewer and reviewee IDs, rating, and comment.</li>
  <li><strong>Response</strong>: Returns a success message or an error if any issues arise during insertion.</li>
</ol>

<hr>

<h3>Function: <code>addRentalReview</code></h3>
<h4>Purpose</h4>
<p>This function allows users to add reviews specifically for rentals.</p>

<h4>Endpoint</h4>
<p><strong>POST</strong> <code>/review/rental</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Review Details</strong>: Gathers the rental review data from the request body.</li>
  <li><strong>Validation</strong>: Checks for necessary fields.</li>
  <li><strong>Insert Rental Review Record</strong>: Adds a new review to the <code>Review</code> table, associating it with the specific rental.</li>
  <li><strong>Response</strong>: Sends a confirmation message upon successful insertion.</li>
</ol>

<hr>

<h3>Function: <code>viewRentalReview</code></h3>
<h4>Purpose</h4>
<p>Fetches all reviews related to a specific rental by <code>rental_id</code>.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/review/Rental/:rental_id</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Rental ID Extraction</strong>: Retrieves the <code>rental_id</code> from the URL parameters.</li>
  <li><strong>Database Query</strong>: Finds all reviews associated with the provided <code>rental_id</code>.</li>
  <li><strong>Response</strong>: Returns a list of reviews for the rental or an error if none are found.</li>
</ol>

<hr>

<h3>Function: <code>viewUserReviews</code></h3>
<h4>Purpose</h4>
<p>Retrieves all reviews for a particular user by <code>Userid</code>.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/review/User/:Userid</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>User ID Extraction</strong>: Extracts <code>Userid</code> from the URL parameters.</li>
  <li><strong>Database Query</strong>: Retrieves reviews where the target is the specified user.</li>
  <li><strong>Response</strong>: Returns the list of user reviews or an error if none are found.</li>
</ol>

<hr>

<h3>Function: <code>editReview</code></h3>
<h4>Purpose</h4>
<p>Enables a user to edit an existing review that they authored.</p>

<h4>Endpoint</h4>
<p><strong>PUT</strong> <code>review/:review_id/:reviewer_id</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Review ID and Reviewer ID</strong>: Retrieves these IDs from the URL parameters.</li>
  <li><strong>Validation and Authorization Check</strong>: Confirms that the review exists and the <code>reviewer_id</code> matches the authenticated user.</li>
  <li><strong>Update Review Content</strong>: Modifies the review content based on new information provided in the request body.</li>
  <li><strong>Response</strong>: Sends a success message or error message if the update fails.</li>
</ol>

<hr>

<h3>Function: <code>deleteReviews</code></h3>
<h4>Purpose</h4>
<p>Allows users to delete a review they have authored by providing the <code>review_id</code>.</p>

<h4>Endpoint</h4>
<p><strong>DELETE</strong> <code>/review/:review_id</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Review ID</strong>: Gets <code>review_id</code> from the URL parameters.</li>
  <li><strong>Authorization Check</strong>: Confirms that the user has permission to delete this review.</li>
  <li><strong>Delete Review</strong>: Removes the review from the <code>Review</code> table.</li>
  <li><strong>Response</strong>: Sends a confirmation message upon successful deletion.</li>
</ol>

<hr>

<h3>Function: <code>searchReview</code></h3>
<h4>Purpose</h4>
<p>Searches for reviews based on a keyword.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/review/data/:name</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract Search Keyword</strong>: Gets <code>name</code> from the URL parameters.</li>
  <li><strong>Database Query</strong>: Searches the <code>Review</code> table for reviews that match the keyword.</li>
  <li><strong>Response</strong>: Returns a list of reviews that match the search criteria.</li>
</ol>

<hr>

<h3>Function: <code>checkAndSendCoupon</code></h3>
<h4>Purpose</h4>
<p>Checks the eligibility of a user for a coupon and sends it via chatting if eligible.</p>

<h4>Endpoint</h4>
<p><strong>GET</strong> <code>/review/send-coupon/:user_id</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>User ID Extraction</strong>: Gets <code>user_id</code> from the URL parameters.</li>
  <li><strong>Eligibility Check</strong>: Verifies if the user qualifies for a coupon.</li>
  <li><strong>Send Coupon</strong>: If eligible, sends a coupon to the user.</li>
  <li><strong>Response</strong>: Returns a success message if the coupon is sent or an error if not eligible.</li>
</ol>

<hr>

<h3>Function: <code>updateUserRatings</code></h3>
<h4>Purpose</h4>
<p>Updates a user’s rating based on the average of all received reviews.</p>

<h4>Endpoint</h4>
<p><strong>PUT</strong> <code>/review/update-user-ratings</code></p>

<h4>Workflow</h4>
<ol>
  <li><strong>Extract User ID</strong>: Obtains the <code>user_id</code> from the request body.</li>
  <li><strong>Calculate New Rating</strong>: Computes the average rating from all reviews for the specified user.</li>
  <li><strong>Update User Record</strong>: Updates the user’s rating in the <code>users</code> table.</li>
  <li><strong>Response</strong>: Returns a success message upon successful rating update.</li>
</ol>

<hr>

<h3>Example Request for <code>/review/user</code></h3>
<pre>
POST /newUserReview
Content-Type: application/json

{
  "reviewer_id":1 ,
    "reviewer_user_id":2 ,
    "rating":4.5 ,
    "comment":"this person is reliable "
}
</pre>
