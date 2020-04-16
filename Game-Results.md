# Game Results Structure
* Scores 
  - Total - total number guessed or explained words
  - Explained - number of explained words
  - Guessed - number of guess words
* Tour-based statistics
  - Number of explained words per tour x per user
  - Number of guess words per tour x per useer
# Game Results Example
```
{
  "score": {
    "Maria": {
      "total": 38,
      "explained": 23,
      "guessed": 15
    },
    "Madeline": {
      "total": 48,
      "explained": 25,
      "guessed": 23
    }
  },
  "explained": [
    {
      "Maria": 10,
      "Madeline": 9,
      "Flora": 5
    },
    {
      "Maria": 8,
      "Madeline": 6,
      "Flora": 4
    },
    {
      "Maria": 5,
      "Madeline": 10,
      "Flora": 10
    }
  ],
  "guessed": [
    {
      "Maria": 3,
      "Madeline": 5,
      "Flora": 9
    },
    {
      "Maria": 8,
      "Madeline": 11,
      "Flora": 2
    },
    {
      "Maria": 4,
      "Madeline": 7,
      "Flora": 5
    }
  ]
}
```