# Putt Forge

Multiplayer mini-golf game, playable in the browser. The server runs on your computer.

## Description

Putt Forge is a mini-golf game in 2D or 3D. You can play alone to beat your records. You can also create a room and play with your friends.

The server is written in Java. It serves the web pages and handles live matches (WebSocket). Accounts, profile pictures, records and statistics are stored in a local database.

The game works on computer, tablet and phone. Devices must be on the same Wi-Fi network as the server.

## Game modes

* **Solo**: train on the courses. Beat your best times and stroke counts.
* **Multiplayer**: create a room with an invitation code. Play in turns, up to 4 players.

## Getting Started

### Dependencies

* Java 17 or newer
* Maven 3.8 or newer
* A recent browser (Chrome, Firefox, Edge or Safari)
* Windows 10/11, macOS 12 or newer, or Linux
* Ports 8080 (HTTP) and 8081 (WebSocket) must be free

### Installing

* Download the project with Git:

```
git clone https://github.com/KylianDrif/putt-forge.git
cd putt-forge
```

* Open the file `config/config.properties` to adjust the settings:

```
http.port=8080
websocket.port=8081
database.path=./data/putt-forge.db
photos.path=./data/photos
```

* The `data/` folder is created on first start. Do not delete it: it contains your accounts.

### Executing program

* Build the project:

```
mvn clean package
```

* Start the server:

```
java -jar target/putt-forge.jar
```

* Open a browser on your computer and go to:

```
http://localhost:8080
```

* To play from a phone on the same Wi-Fi, use your computer's IP address:

```
http://192.168.1.XX:8080
```

* Replace `XX` with your computer's IP address. On Windows, type `ipconfig`. On macOS or Linux, type `ifconfig` or `ip a`.

* To play with friends outside the local network, open port 8080 on your router. You can also use a tunnel, such as ngrok or Cloudflare Tunnel.

## Help

A question or a bug? Please create an issue on GitHub.

## Authors

Contributors and contact info:

* [@KylianDrif](https://www.linkedin.com/in/kylian-drif)

## Version History

* 0.1.0
    * Initial version: server, accounts and solo mode (in progress)
