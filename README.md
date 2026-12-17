# Sociopedia API

This Express service stores profiles and posts in MongoDB. It serves the home feed, tracks friendships and notifications, and retrieves each user’s own, liked and saved posts.

[Frontend](https://github.com/Aryan-Dahiya-23/sociopedia-frontend) · [Full-stack project](https://github.com/Aryan-Dahiya-23/sociopedia)

## Local setup

Use Node.js, npm and a development MongoDB instance. Create `.env` in the repository root. Set the lowercase `secret` to a random development signing secret.

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/sociopedia_dev
PORT=4000
secret=
```

For a local browser, switch the active CORS middleware in [index.js](index.js) from the deployed origin to the existing localhost example. Enable only the line for `http://localhost:3000` and keep credentials enabled.

```sh
npm ci
npm start
```

Check `curl -i 'http://localhost:4000/fetchposts?id=0'`. A new database should return an empty array. Set the frontend’s `VITE_URL` to `http://localhost:4000`. The frontend uploads profile photos to ImgBB and sends this API the resulting URL.

## Development

Run commands from the repository root so `/uploads` resolves to the local uploads directory. `npm test` starts Nodemon for development. For a repeatable manual check, follow [Verify accounts and feed behavior](docs/api.md).

Route handlers live in [contollers](contollers), using the directory spelling in this repository. See [models](models) for the persisted fields.
