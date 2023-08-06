## Real-time playing quiz

#### Introduction
- In this project, we implement real-time playing quiz using Socket.io. Socket.io is a library that enables real-time, bidirectional and event-based communication between the browser and the server. In this project, we use socket.io to create a real-time connection between all clients in the same room. For instance, we use it for displaying all the clients in room and they can chat with each other, displaying quiz questions, display quiz results, etc.
- There is 2 mode in this project : `group` and `battle 1v1` mode. In `group` mode, all clients in the same room will play the quiz together. In `battle 1v1` mode, 2 players will play the quiz together. The winner will be the player who has the highest score.
#### Parser

#### Authentication and authorization with Socket.io
- We're using JWT for authentication and authorization. In order to authenticate and authorize the client, we need to send the JWT token to the server. The client will send the JWT token in the the authentication payload when connecting to the server. The server will verify the JWT token and get the user information from the JWT token. After that, the server will store the user information in the socket object. The client can get the user information from the socket object.
#### Overall description:
| Description         | Method                    | Listen channel          | Emit channel      |
| ------------------- | ------------------------- | ----------------------- | ----------------- |
| Join room           | `handleJoinRoom`          | `JOIN_ROOM`             | `JOINED`          |
| Leave room          | `handleLeaveRoom`         | `LEAVE_ROOM`            | `ROOM_USERS`      |
| Send message        | `handleMessage`           | `SEND_MESSAGE`          | `ROOM_MESSAGES`   |
| Check room host     | `handleCheckIsHost`       | `CHECK_IS_HOST`         | `IS_HOST`         |
| Start quiz          | `handleStartQuiz`         | `START_QUIZ`            | `STARTED`         |
| End quiz            | `handleEndQuiz`           | `END_QUIZ`              | `ENDED`           |
| Get questions       | `handleGetQuestions`      | `GET_QUESTIONS_BY_QUIZ` | `QUESTIONS`       |
| Get next question   | `handleGetNextQuestion`   | `GET_NEXT_QUESTION`     | `NEXT_QUESTION`   |
| Pick answer         | `handlePickAnswer`        | `PICK_ANSWER`           | `ANSWER_RESULT`   |
| Get answer question | `handleGetAnswerQuestion` | `GET_ANSWER_QUESTION`   | `ANSWER_QUESTION` |
| Gif question        | `handleGifQuestion`       | `GET_GIF_QUESTION`      | `GIF_QUESTION`    |
| Get room info       | `handleRoomInfo`          | `GET_ROOM_INFO`         | `ROOM_INFO`       |
| Set private room    | `handleSetPrivateRoom`    | `SET_PRIVATE_ROOM`      | `IS_PRIVATE_ROOM` |
| Set room capacity   | `handleSetRoomCapacity`   | `SET_ROOM_CAPACITY`     | `ROOM_CAPACITY`   |
| Kick user           | `handleKickUser`          | `KICK_USER`             | `BE_KICKED`       |

#### Methods:

##### `handleJoinRoom`
- This method is used to handle the `JOIN_ROOM` event. When the client sends a `JOIN_ROOM` event to the server, the server will handle the event and send a `JOINED` event to the client.
- The client will send the following data to the server:
```typescript
{
    roomPIN: string;
    aliasName: string;
    roomPassword: string;
}
```
- The server will send the following data to the client:
```typescript
{
    status: boolean;
    message: string;
    isJoined: boolean;
}
```
- If the client is successfully joined the room, the `isJoined` will be `true`. Otherwise, it will be `false`.
- After the client joined the room, the server will send a `ROOM_USERS` event to all clients in the room. The `ROOM_USERS` event is used to display all clients in the room.
```typescript
{
    roomParticipants: {
        id: string;
        displayName: string;
        avatar: string;
    }[];
    signal: 'join' | 'leave';
}
```

##### `handleLeaveRoom`

- This method is used to handle the `LEAVE_ROOM` event. When the client sends a `LEAVE_ROOM` event to the server, the server will handle the event and send a `ROOM_USERS` event to all the clients.
- The client will send the following data to the server:
```typescript
{
    roomPIN: string;
}
```
- After the client left the room, the server will send a `ROOM_USERS` event to all clients in the room. The `ROOM_USERS` event is used to display all clients in the room:
```typescript
{
    roomParticipants: {
        id: string;
        displayName: string;
        avatar: string;
    }[];
    signal: 'join' | 'leave';
}
```

##### `handleMessage`

- This method is used to handle the `SEND_MESSAGE` event. When the client sends a `SEND_MESSAGE` event to the server, the server will handle the event and send a `ROOM_MESSAGES` event to all the clients.
- The client will send the following data to the server:
```typescript
{
    roomPIN: string;
    content: string;
}
```

- After the client sends a `SEND_MESSAGE` event to the server, the server will send a `ROOM_MESSAGES` event to all clients in the room. The `ROOM_MESSAGES` event is used to display all messages in the room:
```typescript
{
    user: {
        id: string;
        displayName: string;
        avatar: string;
    };
    content: string;
}
```

##### `handleIsHost`

- This method is used to handle the `IS_HOST` event. When the client sends a `IS_HOST` event to the server, the server will handle the event and send a `IS_HOST` event to the client. The `IS_HOST` event is used to check if the client is the host of the room.

- The client will send the following data to the server:
```typescript
{
    roomPIN: string;
}
```

- After the server receives the `IS_HOST` event, the server will send a `IS_HOST` event to the client:
```typescript
{
    isHost: boolean;
}
```
