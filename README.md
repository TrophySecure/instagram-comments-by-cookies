[Instagram Comments By Cookies](https://apify.com/shareze001/instagram-comments-by-cookies?fpr=data)

# Instagram Comments by Cookies Scraper

This Apify Actor is designed to scrape comments from Instagram posts using cookies. It allows you to retrieve detailed information about comments on a specific post.

## How to Use

### 1. Input Configuration

The Actor requires an input JSON object to define the scraping parameters. The structure of the input is as follows:

```
{
  "cookies": "sessionid=xxxxxx",
  "shortcode": "DNqtnlCP1SA",
  "size": 10
}
```

- **`cookies`**: (Required) The logged-in Instagram session cookie. You can obtain this after logging into Instagram or use the `Actor:shareze001/instagram-cookies` Actor.
- **`shortcode`**: (Required) The shortcode of the Instagram post. For example, in `https://www.instagram.com/p/DNqtnlCP1SA/`, the `DNqtnlCP1SA` part is the shortcode.
- **`size`**: (Required) The number of comments to retrieve. Default is 10.

### 2. Output Data

The Actor returns an array of objects containing information about the comments. The structure of each object is as follows:

```
{
  "id": "123456789",
  "text": "This is an example comment.",
  "createdAt": 1680000000,
  "likeCount": 5,
  "userId": "987654321",
  "username": "example_user",
  "profilePicUrl": "https://example.com/profile_pic.jpg"
}
```

- **`id`**: The unique ID of the comment.
- **`text`**: The content of the comment.
- **`createdAt`**: The timestamp when the comment was created.
- **`likeCount`**: The number of likes the comment received.
- **`userId`**: The unique ID of the user who posted the comment.
- **`username`**: The username of the commenter.
- **`profilePicUrl`**: The URL of the commenter's profile picture.

### 3. Running the Actor

1. Deploy the Actor on the Apify platform.
2. Provide the input JSON in the Actor's input configuration.
3. Run the Actor to scrape data.
4. The results will be available in the Actor's dataset.

### 4. Example Use Case

To scrape comments from an Instagram post:

1. Set the input as:

```
{
  "cookies": "sessionid=xxxxxx",
  "shortcode": "DNqtnlCP1SA",
  "size": 5
}
```
2. Run the Actor.
3. Retrieve the output dataset containing the comment details.

## Notes

- This Actor uses Instagram's public API and requires a valid session cookie.
- Ensure that the input cookies are valid and correspond to a logged-in Instagram account.
- The Actor is optimized for performance but may be subject to rate limits or restrictions imposed by Instagram.