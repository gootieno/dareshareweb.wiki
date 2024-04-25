# Firestore Schema for Game Application

This document outlines the Firestore schema used for a gaming application where users can participate in game sessions, interact with game-related questions, and filter those questions by categories.

## Collections and Documents

### `Games` Collection
Each document represents a game.

- **Document ID**: Unique identifier for each game (e.g., `gameId1`)
- **Fields**:
  - `name`: String - Name of the game (e.g., 'Never Have I Ever')
  - `description`: String - Description of the game (e.g., 'A classic party game.')

### `Categories` Collection
Each document represents a category that can be associated with questions.

- **Document ID**: Unique identifier for each category (e.g., `categoryId1`)
- **Fields**:
  - `name`: String - Name of the category (e.g., 'Adventure')

### `Questions` Collection
Each document represents a question that is linked to a game and a category.

- **Document ID**: Unique identifier for each question (e.g., `questionId1`)
- **Fields**:
  - `text`: String - Text of the question (e.g., 'Never have I ever gone skydiving.')
  - `gameId`: Reference - Link to the `Games` document the question belongs to
  - `categoryId`: Reference - Link to the `Categories` document the question is categorized under

### `GameSessions` Collection
Each document represents a game session initiated by a user, inviting others to join a specific game.

- **Document ID**: Unique identifier for each game session (e.g., `sessionId1`)
- **Fields**:
  - `gameId`: Reference - Link to the `Games` document the session is for
  - `hostUserId`: Reference - Link to the `Users` document of the user who created the session
  - `invitedUsersIds`: Array of References - Links to `Users` documents of invited users
  - `joinedUsersIds`: Array of References - Links to `Users` documents of users who have joined the session
  - `status`: String - Status of the game session (e.g., 'active', 'completed')
  - `createdAt`: Timestamp - The time when the session was created

### `Users` Collection
Each document represents a user.

- **Document ID**: Unique identifier for each user (e.g., `userId1`)
- **Fields**:
  - `username`: String - Username of the user (e.g., 'alice')
  - `email`: String - Email address of the user (e.g., 'alice@example.com')

