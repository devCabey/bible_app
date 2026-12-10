# AI Bible Quotation App

Speak, or play a sermon, and the app shows the Bible verse being quoted within seconds.

It streams microphone audio to the server, transcribes it live with Google Cloud Speech-to-Text, uses GPT-4o to pick out the scripture reference, and looks the verse up in a PostgreSQL database of 25 translations.

## How it works

```mermaid
flowchart LR
    A[Browser microphone<br/>React + TypeScript] -- "16-bit PCM chunks<br/>over Socket.IO" --> B[Node.js server<br/>Express + Socket.IO]
    B -- streaming audio --> C[Google Cloud<br/>Speech-to-Text]
    C -- transcript --> B
    B -- transcript --> D[GPT-4o<br/>reference extraction]
    D -- "John 3 16" --> B
    B -- lookup --> E[(PostgreSQL<br/>bible_verses)]
    E -- verse --> B
    B -- verse text --> A
```

1. **Capture.** The React client records microphone audio and streams it to the server over Socket.IO, with pause and resume.
2. **Transcribe.** The server opens a Google Cloud Speech-to-Text streaming session per connection and writes each audio chunk into it.
3. **Extract.** Each transcript goes to GPT-4o, which returns a normalised reference such as `John 3 16`, or `None` when nothing was quoted.
4. **Look up.** Sequelize finds the verse in the `bible_verses` table, keyed by translation, book, chapter and verse.
5. **Reply.** The server sends the book, chapter, verse, text and translation back over the same socket, or a "no reference found" message with the transcript.

## Tech stack

| Layer | Technology |
| --- | --- |
| Client | React 19, TypeScript, Vite, Tailwind CSS, Socket.IO client, served by Nginx |
| Server | Node.js, Express, Socket.IO, Sequelize |
| Data | PostgreSQL, loaded from SQL files on first start |
| AI | Google Cloud Speech-to-Text (streaming), OpenAI GPT-4o |
| Infrastructure | Docker, Docker Compose |

## Run it locally

You need Docker, a Google Cloud service-account key with Speech-to-Text enabled, and an OpenAI API key.

1. Copy the example environment file and add your OpenAI key:
    ```sh
    cp server/example.env server/.env
    ```
2. Put your Google service-account key in `server/keys/` and set its file name in `GOOGLE_APPLICATION_CREDENTIALS` in `docker-compose.yml`. The `keys` folder is mounted into the container and never committed.
3. Build and start the client, server and database:
    ```sh
    docker-compose up --build -d
    ```
    On first start the server loads the verses into PostgreSQL, which takes a few minutes. Follow it with `docker-compose logs -f backend`.
4. Open http://localhost:3000, allow microphone access and start recording.

| Service | Port |
| --- | --- |
| Client | 3000 |
| Server | 5500 |
| PostgreSQL | 5432 |

Stop everything with `docker-compose down`.

## Project structure

```
client/                  React + TypeScript app (Vite), built and served by Nginx
server/
  index.js               Express + Socket.IO server; syncs the database, then listens
  model/                 Sequelize connection and the BibleVerse model
  utils/
    handleConnection.js  Per-socket speech stream: transcribe, extract, look up, reply
    extractVerse.js      GPT-4o prompt that turns a transcript into a reference
    populateDatabase.js  Loads the SQL verse files into PostgreSQL
    data/                Verse data, one SQL file per translation
docker-compose.yml       Client, server and PostgreSQL
```

## Roadmap

- **Fewer model calls.** Only send final transcripts to GPT-4o, and try a fast regex parser first so the model is the fallback. This cuts cost and latency.
- **Structured references.** Have the model return JSON (`{ book, chapter, verse }`) so books like "1 John" and "Song of Solomon" parse correctly.
- **Translation picker.** Let the user choose the translation the verse comes back in.
- **Production hardening.** Restrict CORS to the client's origin, add tests for reference parsing and the socket flow, and deploy a live demo.

## License

MIT
