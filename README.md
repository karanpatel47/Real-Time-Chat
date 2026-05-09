#Real-Time Chat Application

A real-time chat application built using Spring Boot, WebSocket, STOMP, SockJS, and Bootstrap for instant messaging communication between users.

Features
Real-time bidirectional messaging
WebSocket-based communication
STOMP messaging protocol support
Clean and responsive UI using Bootstrap
Automatic message updates without page refresh
Multiple user support
Lightweight and fast chat interface
Technologies Used
Java
Spring Boot
Spring WebSocket
STOMP Protocol
SockJS
HTML
CSS
JavaScript
Bootstrap

How It Works
Client connects to the WebSocket server using SockJS.
STOMP protocol manages message communication.
Messages are broadcasted through subscribed topics.
Connected users receive messages instantly in real time.
Project Structure

src/
 ├── main/
 │   ├── java/
 │   ├── resources/
 │   └── static/
 
# Setup Instructions

Clone the repository
git clone https://github.com/your-username/Real-Time-Chat.git
Open the project in IntelliJ IDEA or VS Code
Run the Spring Boot application
Open browser:
http://localhost:8080

# Future Improvements 

User authentication
Private messaging
Chat rooms
Online/offline status
Message persistence using database
Emoji and file sharing support

