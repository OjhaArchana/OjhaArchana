# Chatbot Flow Builder

A drag-and-drop editor for designing chatbot conversations as connected message nodes.

**[Live demo](https://chatbot-flow-builder-henna.vercel.app/)**

![Flow editor with four connected message nodes](docs/screenshots/editor.jpg)

## Features

- Drag message nodes from the panel onto the canvas
- Select a node to edit or delete its message
- Connect nodes, with one outgoing connection allowed per node
- Block saving when more than one node is disconnected
- Save the flow to a Convex database and load it again on the next visit

## Tech stack

React, React Flow and Convex.

## Run it locally

You need Node.js and a free [Convex](https://www.convex.dev/) account.

```bash
git clone https://github.com/OjhaArchana/chatbot-flow-builder.git
cd chatbot-flow-builder
npm install
npx convex dev
```

Convex prints your deployment URL. Add it to a `.env.local` file:

```
REACT_APP_CONVEX_URL=https://your-deployment.convex.cloud
```

In a second terminal, start the app at http://localhost:3000:

```bash
npm start
```

## Known limitations

- There is no sign-in yet, so everyone using the demo shares and can overwrite the same saved flow.
- Message is the only node type.

## Next steps

- Separate flows for each user
- More node types, such as questions and conditions
- Tests for the connection and save rules
