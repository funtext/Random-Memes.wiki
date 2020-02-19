### Specify Subreddit

By default the API grabs a random meme from '_memes_', '_dankmemes_', '_meirl_' subreddits. To provide your own custom subreddit use the following endpoint.

Endpoint: [/{subreddit}](https://rndmemes.herokuapp.com/dankmemes)

Example: https://rndmemes.herokuapp.com/dankmemes

Response:
```json
{
"postLink":"https://redd.it/f68dvk",
"subreddit":"dankmemes",
"title":"*visible confusion*",
"url":"https://i.redd.it/zw4z4hscmuh41.png"
}```