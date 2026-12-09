# Socket Games

## Description

Socket Games is a project that allows you to play two-player games like Tic-Tac-Toe and Reversi with friends. You can host a game on a local server and play with others on the same Wi-Fi network. For playing remotely, it supports using platforms like ngrok to make your local server accessible from anywhere.

## Features

*   **Multiplayer Gaming:** Enjoy classic two-player games with friends.
*   **Local Network Play:** Easily host games and connect with players on the same Wi-Fi.
*   **Remote Play:** Use tools like ngrok to play with friends anywhere in the world.
*   **Smooth Gameplay:** Designed for a seamless and enjoyable gaming experience.
*   **In-Game AI Bot:** Practice your skills or play solo against an AI opponent.
*   **In-Game Chat:** Communicate with your opponent directly within the game.
*   **Moderation Tools:** Built-in features for managing games and users.

## Tech Stack

*   **Backend:** Node.js
*   **Frontend:** Vanilla JavaScript, Tailwind CSS

## Prerequisites

Before you begin, ensure you have the following installed on your system:

*   Node.js (LTS version recommended)

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <https://github.com/jsChief/socket_games.git>
    cd socket_games
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

## Usage

1.  **Start the server:**
    Navigate to the project directory in your terminal and run:
    ```bash
    npm run start
    ```
    This will start the Node.js server, making the game accessible.

2.  **Playing Locally:**
    *   Open your web browser and go to `http://localhost:3000` (or the port your application runs on).
    *   Start a new game. If you are hosting, your friends on the same network can connect by entering your local IP address followed by the port number (e.g., `http://192.168.1.100:3000`).

3.  **Playing Remotely (using ngrok):**
    *   Download and install [ngrok](https://ngrok.com/).
    *   In a new terminal window, run ngrok to expose your local server:
        ```bash
        ngrok http 3000
        ```
        *(Replace `3000` with the port your Node.js server is running on if it's different.)*
    *   ngrok will provide you with a public URL (e.g., `https://your-random-subdomain.ngrok.io`). Share this URL with your friends so they can connect to your game from anywhere.

4.  **Moderation Commands:**
    For details on available moderation commands and administrative features, please refer to the `admin` related files within the project.

## Contributing

We welcome contributions to Socket Games! If you'd like to help improve the project, you can:

*   **Report Bugs:** If you find any issues, please open an issue on GitHub.
*   **Suggest Features:** Have an idea for a new game or feature? Let us know by opening an issue.
*   **Submit Pull Requests:** If you'd like to contribute code, please fork the repository and submit a pull request with your changes.

## License

MIT


## Demo / Screenshots

<img width="1111" height="488" alt="Screenshot 2026-12-09 163528" src="https://github.com/user-attachments/assets/14e44a40-5136-4030-947c-87d7a49784f0" />
<img width="1109" height="563" alt="screencapture-localhost-3001-2026-12-09-16_31_47" src="https://github.com/user-attachments/assets/46811c55-50b2-4050-9cb4-98fa4c92e0d3" />

