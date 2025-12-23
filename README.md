# Connect 4

A real-time multiplayer Connect 4 game built with Go and React.

**Live:** [https://connect4-client-gamma.vercel.app/](https://connect4-client-gamma.vercel.app/)

## What it does
-   **Play Online**: Challenge other players in real-time.
-   **Play vs Bot**: If no opponent is found within 10 seconds, a smart Bot joins.
-   **Google & Guest Login**: Sign in with Google or play instantly as a Guest.
-   **Ghost Disc**: See exactly where your disc will land before you click.
-   **Leaderboard**: Track top players and your own wins/games.
-   **Session Persistence**: Stay logged in for 7 days.
-   **Reconnection**: Seamlessly rejoin your game if you refresh.

## Stack
-   **Backend**: Go (Golang) + `gorilla/websocket` + `pgx`
-   **Frontend**: React (Vite) + TypeScript + `react-oauth/google`
-   **Database**: PostgreSQL (NeonDB)
-   **Hosting**: Render (Backend) + Vercel (Frontend)

## Running Locally

### Backend
1.  Navigate to the server directory:
    ```bash
    cd server
    ```
2.  Set up your Database URL (or use local Postgres):
    -   *Note: Code currently has hardcoded URL for demo, but respects `DATABASE_URL` env var.*
3.  Run the server:
    ```bash
    go run main.go
    ```
    Server starts on `localhost:8082`.

### Frontend
1.  Navigate to the client directory:
    ```bash
    cd client
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the development server:
    ```bash
    npm run dev
    ```
    Open `http://localhost:5173` in your browser.

## Environment Variables
**Backend**
-   `DATABASE_URL`: PostgreSQL connection string (NeonDB).
-   `PORT`: Server port (default 8082).

**Frontend** (Hardcoded in `App.tsx` / `config` for this demo)
-   `GOOGLE_CLIENT_ID`: Your Google OAuth Client ID.
-   WebSocket URL: `wss://connect4server.onrender.com/ws`

## How the Bot Works
The bot uses a heuristic strategy:
1.  **Win Check**: Can I win right now? -> **Do it.**
2.  **Block Check**: Can the opponent win next turn? -> **Block them.**
3.  **Center Preference**: Otherwise, prioritize the center column for better control.
4.  **Randomness**: Adds slight randomness to avoid being 100% predictable in neutral states.
