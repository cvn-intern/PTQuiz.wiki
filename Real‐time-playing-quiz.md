## Socket specification
#### What do we use socket for?
- Socket.io is a library that enables real-time, bidirectional and event-based communication between the browser and the server.
- In this project, we use socket.io to create a real-time connection between all clients in the same room. For instance, we use it for displaying all the clients in room and they can chat with each other, displaying quiz questions, display quiz results, etc.
#### Authentication and authorization with Socket.io
- Socket.io does not support authentication and authorization out of the box. Therefore, we need to implement it ourselves. We use JWT to authenticate and authorize the client.
- `WebSocketJwtGuard` is used to verify the token sent from the client to the server. If the token is valid, the client can access the socket server. Otherwise, the client will be disconnected.
- `@UseGuards(WebSocketJwtGuard)` is used to apply the `WebSocketJwtGuard` to the entire `SocketGateway` class.
#### Overall description:
| Description             | Method                       | Listen channel            | Emit channel       |
| ----------------------- | ---------------------------- | ------------------------- | ------------------ |
| Join room               | `handleJoinRoom`             | `JOIN_ROOM`               | `JOINED`           |
| Leave room              | `handleLeaveRoom`            | `LEAVE_ROOM`              | `ROOM_USERS`       |
| Send message            | `handleMessage`              | `SEND_MESSAGE`            | `ROOM_MESSAGES`    |
| Check if user is host   | `handleIsHost`               | `IS_HOST`                 | `IS_HOST`          |
| Start game              | `handleStartQuiz`            | `START_GAME`              | `STARTED`          |
| End game                | `handleEndGame`              | `END_GAME`                | `ENDED`            |
| Get quiz questions      | `handleGetQuestions`         | `GET_QUIZ_QUESTIONS`      | `QUIZ_QUESTIONS`   |
| Change question pointer | `handleGetQuestion`          | `CHANGE_QUESTION_POINTER` | `QUESTION_POINTER` |
| Pick answer             | `handlePickAnswer`           | `PICK_ANSWER`             | `ANSWER_RESULT`    |
| Get answer question     | `handleGetAnswerQuestion`    | `GET_ANSWER_QUESTION`     | `ANSWER_QUESTION`  |
| Show gif question       | `handleGifQuestion`          | `GIF_QUESTION`            | `GIF_QUESTION`     |
| Get room info           | `handleRoomInfo`             | `GET_ROOM_INFO`           | `ROOM_INFO`        |
| Change room visibility  | `handleChangeRoomVisibility` | `CHANGE_ROOM_VISIBILITY`  | `ROOM_VISIBILITY`  |
| Change room count       | `handleChangeRoomCount`      | `CHANGE_ROOM_COUNT`       | `ROOM_COUNT`       |
| Kick user               | `handleKickUser`             | `KICK_USER`               | `BE_KICKED`        |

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
