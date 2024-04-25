# API Documentation

This documentation provides detailed information about the REST API endpoints available in our gaming application. These endpoints allow you to interact with game data, including retrieving and managing game sessions, games, categories, and questions.

## Games Endpoints

### Get All Games

- **Endpoint**: `GET /api/games`
- **Description**: Retrieves a list of all games stored in the database.
- **Response**:
  - **Status**: `200 OK`
  - **Content**:
    ```json
    [
      {
        "id": "gameId1",
        "name": "Game Name",
        "description": "Game Description"
      },
      {
        "id": "gameId2",
        "name": "Another Game",
        "description": "Another Description"
      }
    ]
    ```
- **Error Response**:
  - **Status**: `500 Internal Server Error`
  - **Content**: `"Error message"`

***

### Get Categories for a Specific Game

- **Endpoint**: `GET /api/games/{gameId}/categories`
- **Parameters**:
  - `gameId` (required): The unique identifier of the game.
- **Description**: Retrieves all categories associated with a specific game.
- **Response**:
  - **Status**: `200 OK`
  - **Content**:
    ```json
    [
      {
        "id": "categoryId1",
        "name": "Category Name",
        "description": "Category Description"
      }
    ]
    ```
- **Error Response**:
  - **Status**: `500 Internal Server Error`
  - **Content**: `"Error message"`


***

### Get Questions for a Specific Game

- **Endpoint**: `GET /api/games/{gameId}/questions`
- **Parameters**:
  - `gameId` (required): The unique identifier of the game.
- **Description**: Retrieves all questions associated with a specific game.
- **Response**:
  - **Status**: `200 OK`
  - **Content**:
    ```json
    [
      {
        "id": "questionId1",
        "text": "Question text",
        "category": "Category of question"
      }
    ]
    ```
- **Error Response**:
  - **Status**: `500 Internal Server Error`
  - **Content**: `"Error message"`


***

## Game Sessions Endpoint
### Get a Specific Game Session

- **Endpoint**: `GET /api/game-sessions/{sessionId}`
- **Parameters**:
  - `sessionId` (required): The unique identifier of the game session.
- **Description**: Retrieves details of a specific game session.
- **Response**:
  - **Status**: `200 OK`
  - **Content**:
    ```json
    {
      "id": "sessionId",
      "gameId": "gameId",
      "hostUserId": "hostUserId",
      "invitedUsersIds": ["userId1", "userId2"],
      "joinedUsersIds": ["userId1"],
      "status": "active"
    }
    ```
- **Error Responses**:
  - **Status**: `404 Not Found`
  - **Content**: `"Game session not found"`
  - **Status**: `500 Internal Server Error`
  - **Content**: `"Error message"`
