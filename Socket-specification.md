<!-- import { MessageDto } from './../dto/message.dto';
import { CryptoService } from './../../crypto/crypto.service';
import { UseGuards, Logger } from '@nestjs/common';
import {
    WebSocketGateway,
    ConnectedSocket,
    OnGatewayInit,
    OnGatewayConnection,
    OnGatewayDisconnect,
    WebSocketServer,
    WsException,
    MessageBody,
    SubscribeMessage,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';
import { SocketService } from '../socket.service';
import { AnswerDto, GifQuestionDto, RoomPinDto } from '../dto';
import { QuestionPointerDto } from '../dto/questionPointer.dto';
import { WebSocketJwtGuard } from '../WebSocketJwtGuard.guard';
import { SocketClient } from '../socketClient.class';
import { SocketError } from '../../error';
import { EmitChannel, ListenChannel } from '../socketChannel.enum';
import { QuestionIdDto } from '../dto/questionId.dto';
import { JoinRoomDto } from '../dto/joinRoom.dto';
import { EndGameDto } from '../dto/endGame.dto';
import { ChangeRoomVisibilityDto } from '../dto/changeRoomVisibility.dto';
import { ChangeRoomCountDto } from '../dto/changeRoomCount.dto';
import { KickUserDto } from '../dto/kickUser.dto';

@WebSocketGateway(8082, {
    cors: {
        origin: '*',
    },
    transports: ['websocket'],
    path: '/socket.io',
})
@UseGuards(WebSocketJwtGuard)
export class SocketGateway
    implements OnGatewayInit, OnGatewayConnection, OnGatewayDisconnect
{
    @WebSocketServer() server: Server;

    constructor(
        public socketService: SocketService,
        private cryptoService: CryptoService,
    ) {}

    private logger: Logger = new Logger('SocketGateway');

    handleConnection(@ConnectedSocket() client: Socket): void {
        this.logger.log(`Client connected: ${client.id}`);
    }
    async handleDisconnect(@ConnectedSocket() client: Socket) {
        try {
            const { roomPIN, isHost } =
                await this.socketService.leaveRoomImmediately(client.id);
            if (roomPIN) {
                const roomParticipants =
                    await this.socketService.getRoomParticipants(roomPIN);
                this.server.to(roomPIN).emit(EmitChannel.ROOM_USERS, {
                    roomParticipants,
                    signal: 'leave',
                });
                client.leave(roomPIN);
                if (isHost) {
                    this.server.to(roomPIN).emit(EmitChannel.HOST_LEFT, {
                        isHost,
                    });
                }
            }
        } catch (error) {}
    }

    afterInit() {
        this.logger.log('Socket server initialized');
    }

    @SubscribeMessage(ListenChannel.JOIN_ROOM)
    async handleJoinRoom(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: JoinRoomDto,
    ) {
        try {
            const { roomPIN, aliasName, roomPassword } = data;
            const isHost = await this.socketService.checkRoomHost(
                roomPIN,
                client.user.id,
            );
            const result = await this.socketService.joinRoom(
                roomPIN,
                client.user.id,
                client.id,
                aliasName,
                roomPassword,
                isHost,
            );
            if (result.status === true) {
                client.join(roomPIN);
                const roomParticipants =
                    await this.socketService.getRoomParticipants(roomPIN);
                this.server.to(roomPIN).emit(EmitChannel.ROOM_USERS, {
                    roomParticipants,
                    signal: 'join',
                });
                client.emit(EmitChannel.JOINED, {
                    ...result,
                    isJoined: true,
                });
            } else {
                client.emit(EmitChannel.JOINED, {
                    ...result,
                    isJoined: false,
                });
            }
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.LEAVE_ROOM)
    async handleLeaveRoom(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: RoomPinDto,
    ) {
        try {
            const { roomPIN } = data;
            const { isHost } = await this.socketService.leaveRoom(
                roomPIN,
                client.user.id,
                client.id,
            );
            client.leave(roomPIN);
            const roomParticipants =
                await this.socketService.getRoomParticipants(roomPIN);
            this.server.to(roomPIN).emit(EmitChannel.ROOM_USERS, {
                roomParticipants,
                signal: 'leave',
            });
            if (isHost) {
                this.server.to(roomPIN).emit(EmitChannel.HOST_LEFT, {
                    isHost,
                });
            }
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.SEND_MESSAGE)
    async handleMessage(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: MessageDto,
    ) {
        try {
            const { content, roomPIN } = data;
            this.server.to(roomPIN).emit(EmitChannel.ROOM_MESSAGES, {
                user: {
                    id: client.user.id,
                    displayName: client.aliasName,
                    avatar: client.aliasAvatar,
                },
                content,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }
    @SubscribeMessage(ListenChannel.IS_HOST)
    async handleIsHost(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: RoomPinDto,
    ) {
        try {
            const { roomPIN } = data;
            const isHost = await this.socketService.checkRoomHost(
                roomPIN,
                client.user.id,
            );
            client.emit(EmitChannel.IS_HOST, {
                isHost,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.START_GAME)
    async handleStartQuiz(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: RoomPinDto,
    ) {
        try {
            const { roomPIN } = data;
            await this.socketService.startGame(roomPIN, client.user.id);
            this.server.to(roomPIN).emit(EmitChannel.STARTED, {
                isStarted: true,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.END_GAME)
    async handleEndGame(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: EndGameDto,
    ) {
        try {
            const { roomPIN, participants } = data;
            await this.socketService.endGame(roomPIN, client.user.id);
            this.server.to(roomPIN).emit(EmitChannel.ENDED, {
                isEnded: true,
                participants,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.GET_QUIZ_QUESTIONS)
    async handleGetQuestions(
        @ConnectedSocket() client: Socket,
        @MessageBody() data: RoomPinDto,
    ) {
        try {
            const { roomPIN } = data;
            const questions = await this.socketService.getQuestions(roomPIN);
            this.server.to(roomPIN).emit(EmitChannel.QUIZ_QUESTIONS, questions);
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.CHANGE_QUESTION_POINTER)
    async handleGetQuestion(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: QuestionPointerDto,
    ) {
        try {
            const { roomPIN, questionPointer } = data;
            const isHost = await this.socketService.checkRoomHost(
                roomPIN,
                client.user.id,
            );
            if (!isHost) {
                throw new WsException({
                    message: SocketError.SOCKET_ROOM_PERMISSION_DENIED,
                });
            }
            this.server.to(roomPIN).emit(EmitChannel.QUESTION_POINTER, {
                questionPointer,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.PICK_ANSWER)
    async handlePickAnswer(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: AnswerDto,
    ) {
        try {
            const result = await this.socketService.pickAnswer(
                client.id,
                client.user.id,
                data,
            );
            client.emit(EmitChannel.ANSWER_RESULT, {
                ...result,
            });
            const scoreBoard = await this.socketService.getScoreBoard(
                data.roomPIN,
                data.answer.questionId,
            );
            const hostSocketId = await this.socketService.getHostSocketId(
                data.roomPIN,
            );
            if (!data.isBattle) {
                this.server
                    .to(hostSocketId)
                    .emit(EmitChannel.SCORE_BOARD, scoreBoard);
            } else {
                this.server
                    .to(data.roomPIN)
                    .emit(EmitChannel.SCORE_BOARD, scoreBoard);
            }
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.GET_ANSWER_QUESTION)
    async handleGetAnswerQuestion(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: QuestionIdDto,
    ) {
        try {
            const { questionId } = data;
            const answer = await this.socketService.getAnswerQuestion(
                questionId,
            );
            const decryptAnswer = await this.cryptoService.encryptData(
                JSON.stringify(answer),
            );
            client.emit(EmitChannel.ANSWER_QUESTION, decryptAnswer);
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.GIF_QUESTION)
    async handleGifQuestion(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: GifQuestionDto,
    ) {
        try {
            this.server.to(data.roomPIN).emit(EmitChannel.GIF_QUESTION, {
                isShowGif: data.isShowGif,
                isShowOption: data.isShowOption,
                duration: data.duration,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.GET_ROOM_INFO)
    async handleRoomInfo(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: RoomPinDto,
    ) {
        try {
            const { roomPIN } = data;
            const roomInfo = await this.socketService.getRoomInfo(
                roomPIN,
                client.user.id,
            );
            client.emit(EmitChannel.ROOM_INFO, roomInfo);
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.CHANGE_ROOM_VISIBILITY)
    async handleChangeRoomVisibility(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: ChangeRoomVisibilityDto,
    ) {
        try {
            const { roomId, isPublic } = data;
            const result = await this.socketService.changeRoomVisibility(
                roomId,
                client.user.id,
                isPublic,
            );
            client.emit(EmitChannel.ROOM_VISIBILITY, {
                isPublic: result,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.CHANGE_ROOM_COUNT)
    async handleChangeRoomCount(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: ChangeRoomCountDto,
    ) {
        try {
            const { roomId, count } = data;
            if (typeof count !== 'number') {
                throw new WsException({
                    message: SocketError.SOCKET_INVALID_FORMAT,
                });
            }
            const result = await this.socketService.changeRoomCount(
                roomId,
                client.user.id,
                count,
            );
            this.server.to(result.PIN).emit(EmitChannel.ROOM_COUNT, {
                count: result.count,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }

    @SubscribeMessage(ListenChannel.KICK_USER)
    async handleKickUser(
        @ConnectedSocket() client: SocketClient,
        @MessageBody() data: KickUserDto,
    ) {
        try {
            const { roomId, participantId } = data;
            const { participant } = await this.socketService.findUserSocketId(
                roomId,
                client.user.id,
                participantId,
            );
            this.server.to(participant.socketId).emit(EmitChannel.BE_KICKED, {
                beKicked: true,
            });
        } catch (error) {
            throw new WsException({
                message: error.message,
            });
        }
    }
} -->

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
