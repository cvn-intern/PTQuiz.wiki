## Socket specification
#### Socket guard
- `WebSocketJwtGuard` is used to verify the token sent from the client to the server. If the token is valid, the client will be connected to the server. Otherwise, the client will be disconnected from the server.
- `@UseGuards(WebSocketJwtGuard)` is used to apply the `WebSocketJwtGuard` to the entire `SocketGateway` class.
#### Overall description:
Description | Method | Listen channel | Emit channel
--- | --- | --- | ---
Join room | `handleJoinRoom` | `JOIN_ROOM` | `JOINED`
Leave room | `handleLeaveRoom` | `LEAVE_ROOM` | `ROOM_USERS`
Send message | `handleMessage` | `SEND_MESSAGE` | `ROOM_MESSAGES`
Check if user is host | `handleIsHost` | `IS_HOST` | `IS_HOST`
Start game | `handleStartQuiz` | `START_GAME` | `STARTED`
End game | `handleEndGame` | `END_GAME` | `ENDED`
Get quiz questions | `handleGetQuestions` | `GET_QUIZ_QUESTIONS` | `QUIZ_QUESTIONS`
Change question pointer | `handleGetQuestion` | `CHANGE_QUESTION_POINTER` | `QUESTION_POINTER`
Pick answer | `handlePickAnswer` | `PICK_ANSWER` | `ANSWER_RESULT`
Get answer question | `handleGetAnswerQuestion` | `GET_ANSWER_QUESTION` | `ANSWER_QUESTION`
Show gif question | `handleGifQuestion` | `GIF_QUESTION` | `GIF_QUESTION`
Get room info | `handleRoomInfo` | `GET_ROOM_INFO` | `ROOM_INFO`
Change room visibility | `handleChangeRoomVisibility` | `CHANGE_ROOM_VISIBILITY` | `ROOM_VISIBILITY`
Change room count | `handleChangeRoomCount` | `CHANGE_ROOM_COUNT` | `ROOM_COUNT`
Kick user | `handleKickUser` | `KICK_USER` | `BE_KICKED`