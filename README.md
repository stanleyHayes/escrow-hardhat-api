# escrow-hardhat-api

escrow hardhat api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `escrows`, `escrow`.

## Repository layout

- `src/` — 6 tracked file(s); source examples: `src/config/db.js`, `src/config/keys.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/escrow-hardhat-api.git
cd escrow-hardhat-api
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon src/index.js`).
- `npm run start` — runs the declared `start` script (`node src/index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [src/config/db.js](src/config/db.js)
- [src/config/keys.js](src/config/keys.js)
- [src/controllers/escrows.js](src/controllers/escrows.js)
- [src/index.js](src/index.js)
- [src/models/escrow.js](src/models/escrow.js)
- [src/routes/escrows.js](src/routes/escrows.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
