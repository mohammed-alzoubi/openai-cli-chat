# OpenAI CLI Chat

![JavaScript and Node.js](https://skillicons.dev/icons?i=js,nodejs&theme=dark)

A small Node.js command-line prototype that accepts terminal input and calls the OpenAI Responses API.

## Technologies

JavaScript, Node.js, the OpenAI JavaScript SDK, `dotenv`, and Node's `readline` module.

## Run locally

1. Install a Node.js version compatible with the committed dependencies.
2. Run `npm ci` in the repository root.
3. Create a local `.env` file containing your own `OPENAI_API_KEY`. Keep that file out of Git.
4. Run:

   ```sh
   node index.js
   ```

Use Ctrl+C to stop the process. API access/model availability and usage charges depend on the configured OpenAI project. An API key or credits are not included.

## Prototype scope

This is a small learning project, not a deployed service or production chatbot. The current `npm test` command is a placeholder rather than a working test suite. JavaScript syntax checking with `node --check index.js` passed during profile review; no paid API call or end-to-end runtime test was performed.

## Repository cleanup to review

The repository also contains a data archive and a nested coursework entry unrelated to the CLI's core purpose. Review those separately before removal; this README does not authorize deleting them.

## Credentials

The source reads `OPENAI_API_KEY` from the environment. Never commit a real key, include it in screenshots, or put it directly in `index.js`. Verify that `.env` and any other local credential files are ignored before adding them.
