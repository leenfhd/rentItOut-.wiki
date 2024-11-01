<h2>Tables</h2>

<h3>user</h3>
<p>Stores information about users registered on the platform.</p>
<ul>
    <li><strong>Columns</strong>: <code>userID</code>, <code>userName</code>, <code>email</code>, <code>password</code>, <code>skill</code>, <code>admin</code></li>
    <li><strong>Notes</strong>: <code>admin</code> column is a flag to indicate if the user is an admin or a normal user (0 for normal user, 1 for admin)</li>
</ul>

<h3>Items</h3>
<p>Stores the items that users can rent.</p>
<ul>
    <li><strong>Columns</strong>: <code>item_id</code>, <code>user_id</code>, <code>title</code>, <code>description</code>, <code>category</code>, <code>price_per_day</code>, <code>dynamic_price</code>, <code>location</code>, <code>condition</code>, <code>availability</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>user_id</code> links to the owner of the item. <code>dynamic_price</code> indicates if pricing is dynamic. <code>availability</code> shows whether the item is available for rent.</li>
</ul>

<h3>Messages</h3>
<p>Stores communication between renters and owners.</p>
<ul>
    <li><strong>Columns</strong>: <code>message_id</code>, <code>sender_id</code>, <code>receiver_id</code>, <code>rental_id</code>, <code>content</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>rental_id</code> links to the associated rental transaction (if applicable). <code>created_at</code> is the date when the message was sent.</li>
</ul>

<h3>Coupons</h3>
<p>Stores coupon codes and discounts available on the platform.</p>
<ul>
    <li><strong>Columns</strong>: <code>coupon_id</code>, <code>code</code>, <code>discount_percent</code>, <code>valid_from</code>, <code>valid_until</code></li>
    <li><strong>Notes</strong>: <code>valid_from</code> and <code>valid_until</code> specify the start and expiry dates for the coupon.</li>
</ul>

<h3>Notifications</h3>
<p>Stores notifications for users.</p>
<ul>
    <li><strong>Columns</strong>: <code>notification_id</code>, <code>user_id</code>, <code>message</code>, <code>status</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>status</code> can be either 'unread' or 'read'. <code>user_id</code> indicates the recipient of the notification.</li>
</ul>

<h3>Wishlists</h3>
<p>Tracks items that users have saved to their wishlist.</p>
<ul>
    <li><strong>Columns</strong>: <code>wishlist_id</code>, <code>user_id</code>, <code>item_id</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>user_id</code> is the user who added the item, and <code>created_at</code> is the date when the item was added to the wishlist.</li>
</ul>

<h3>Rentals</h3>
<p>Tracks rental transactions.</p>
<ul>
    <li><strong>Columns</strong>: <code>rental_id</code>, <code>item_id</code>, <code>renter_id</code>, <code>owner_id</code>, <code>start_date</code>, <code>end_date</code>, <code>late_fee</code>, <code>status</code>, <code>total_price</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>status</code> can be 'ongoing', 'completed', or 'cancelled'. <code>late_fee</code> is applied if applicable.</li>
</ul>

<h3>Reviews</h3>
<p>Stores reviews for both renters and items.</p>
<ul>
    <li><strong>Columns</strong>: <code>review_id</code>, <code>rental_id</code>, <code>reviewer_id</code>, <code>reviewed_user_id</code>, <code>rating</code>, <code>comment</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>reviewed_user_id</code> is the user being reviewed. <code>rating</code> is a decimal value, and <code>created_at</code> is the date the review was submitted.</li>
</ul>

<h3>Insurance Claims</h3>
<p>Tracks insurance and damage protection for rented items.</p>
<ul>
    <li><strong>Columns</strong>: <code>claim_id</code>, <code>rental_id</code>, <code>user_id</code>, <code>description</code>, <code>status</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>status</code> can be 'pending', 'approved', or 'rejected'. <code>description</code> provides details of the damage or issue.</li>
</ul>

<h3>Logistics</h3>
<p>Tracks delivery/pickup logistics for rentals if needed.</p>
<ul>
    <li><strong>Columns</strong>: <code>logistics_id</code>, <code>rental_id</code>, <code>pickup_method</code>, <code>delivery_address</code>, <code>status</code>, <code>created_at</code></li>
    <li><strong>Notes</strong>: <code>pickup_method</code> can be 'in_person' or 'delivery'. <code>status</code> indicates the current logistics status (e.g., 'pending', 'in_transit', 'delivered', 'returned').</li>
</ul>
https://github.com/leenfhd/rentItOut-/blob/Raghad/RentItOut.drawio.png
<h2>UML Diagram</h2>
<p>The UML diagram below explains how the database was structured and illustrates the relationships between tables.</p>

<!-- Add the UML image -->
<img src="https://github.com/leenfhd/rentItOut-/blob/Raghad/RentItOut.drawio.png" alt="UML Diagram of the Database" style="width:100%; max-width:600px;">
