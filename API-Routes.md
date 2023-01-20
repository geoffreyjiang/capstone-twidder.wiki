# Tweets
- Get all businesses 
    - GET: /api/tweets
- Add a tweet 
    - POST: /api/tweets
- Edit a tweet
    - PUT: /api/tweets/:id
- Delete a tweet 
    - DELETE: /api/tweets/:id
- Get tweet data by id 
    - GET: /api/tweets/:id

# Replies
- Create a reply for a tweet based on the tweet's id 
    - POST: /api/tweets/:id
- Get all replies for the tweet by the tweet's id 
    - GET: /api/tweets/:id/replies
- Edit a reply 
    - PUT: /api/replies/:id
- Delete a reply 
    - DELETE: /api/replies/:id

# Likes - partial
- Like a tweet id
    - POST: /api/tweets/:id
- Unlike a tweet id
    - Delete: /api/tweets/:id


# DM - partial
- Allows sending user to send a direct message to receiving user
    - POST: /api/user/:id/dm
- Receiving user can get direct message from sending user
    - GET: /api/user/:id/dm
