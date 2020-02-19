### Specify count (MAX 100)

In order to get multiple memes in a single request specify the count with the following endpoint.

Endpoint: [/{count}](https://rndmemes.herokuapp.com/2)

Example: https://rndmemes.herokuapp.com/2

Response:

```json
{
  "count": 2,
  "memes": [
    {
      "postLink": "https://redd.it/d5bn24",
      "subreddit": "meirl",
      "title": "meirl",
      "url": "https://i.redd.it/6wjb8gibu2n31.jpg"
    },
    {
      "postLink": "https://redd.it/d4zipy",
      "subreddit": "meirl",
      "title": "Me🚐irl",
      "url": "https://i.redd.it/hyl6fgweswm31.jpg"
    }
  ]
}
```
