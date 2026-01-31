# TweetAnything

A lightweight Go HTTP server that enables tweeting via URL endpoints. Send a GET request to a specific URL path and the server will post it as a tweet to Twitter.

## Features

- **URL-Based Tweeting**: Convert URL paths into tweets
- **Simple HTTP Server**: Runs on port 8080
- **URL-Encoded Messages**: Supports spaces via `+` character encoding
- **OAuth 1.0 Authentication**: Secure Twitter API integration
- **Tweet Link Response**: Returns the URL of the created tweet

## Tech Stack

- **Go** - Programming language
- **net/http** - Built-in HTTP server
- **go-twitter** - Twitter API client library by dghubble
- **oauth1** - OAuth 1.0 authentication library by dghubble

## Requirements

- Go 1.11+
- Twitter Developer Account with API credentials

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/TweetAnything.git
   cd TweetAnything
   ```

2. Install dependencies:
   ```bash
   go get github.com/dghubble/go-twitter/twitter
   go get github.com/dghubble/oauth1
   ```

3. Configure Twitter API credentials in `main.go`:
   ```go
   var consumerKey = "your-consumer-key"
   var consumerSecret = "your-consumer-secret"
   var accessToken = "your-access-token"
   var accessSecret = "your-access-secret"
   ```

4. Build and run:
   ```bash
   go run main.go
   ```

## Usage

The server listens on port 8080. To post a tweet, send a request to the `/and/` endpoint with your message:

```bash
# Tweet "Hello World"
curl http://localhost:8080/and/Hello+World

# Tweet "This is my tweet"
curl http://localhost:8080/and/This+is+my+tweet
```

### URL Format

```
http://localhost:8080/and/{message}
```

- Replace spaces with `+` characters
- The `/and/` prefix is required
- Message appears after the prefix

### Response

The server responds with:
1. An echo of the URL path
2. Console output of the tweet URL (e.g., `https://twitter.com/androidFinal/Status/123456789`)

## Project Structure

```
TweetAnything/
├── main.go          # Main application with HTTP server and Twitter integration
└── README.md        # Project documentation
```

## API Functions

### `main()`
Initializes the HTTP server on port 8080 and sets up the request handler.

### `parseTweet(s string)`
Parses the URL path and extracts the message:
- Checks for `/and/` prefix
- Removes the prefix (first 5 characters)
- Converts `+` characters to spaces
- Calls `Tweet()` with the formatted message

### `Tweet(message string)`
Posts the message to Twitter:
- Configures OAuth 1.0 authentication
- Creates Twitter API client
- Posts the status update
- Prints the resulting tweet URL

## Getting Twitter API Credentials

1. Go to [Twitter Developer Portal](https://developer.twitter.com/)
2. Create a new project and app
3. Generate Consumer Keys (API Key and Secret)
4. Generate Access Token and Secret
5. Ensure the app has Read and Write permissions

## Security Note

Store API credentials securely using environment variables in production:

```go
var consumerKey = os.Getenv("TWITTER_CONSUMER_KEY")
var consumerSecret = os.Getenv("TWITTER_CONSUMER_SECRET")
var accessToken = os.Getenv("TWITTER_ACCESS_TOKEN")
var accessSecret = os.Getenv("TWITTER_ACCESS_SECRET")
```

## License

MIT License
