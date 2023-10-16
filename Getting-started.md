# Starting point
MyFin is a **self-hosted** solution. That means that in order for you to use the frontends ([android](https://github.com/afaneca/myfin-android) or [web](https://github.com/afaneca/myfin)) you need to first setup and launch your own instance of the [API](https://github.com/afaneca/myfin) in your own server. You can find instructions on how to do that in [the wiki](https://github.com/afaneca/myfin-api/wiki/Getting-started).


# Initial Setup
1. Upload this project into your server (using `git clone` is the recommended path)
2. Create a new mysql table (and corresponding user). Save those credentials for the next step
3. Create `.env` file in the root directory with the following structure (you can use `.env.example` as a starting point):
````sh
DB_TABLE="XYZ"
DB_USER="XYZ"
DB_PW="XYZ"
DB_PORT="XYZ"
DATABASE_URL="mysql://${DB_USER}:${DB_PW}@localhost:${DB_PORT}/${DB_TABLE}?schema=public"
LOGGING="false" # THINK TWICE ABOUT ENABLING IN PROD
BYPASS_SESSION_CHECK="false" # DO NOT ENABLE IN PROD
ENABLE_USER_SIGNUP="false"
PORT=3001 # optional; defines the port where the app will be running (defaults to `3001`)
````
4. Install the required dependencies:
```sh
npm install
```
5. Generate the DB schema:
````sh
npm run db:deploy
````
6. Run the NodeJS project:
````sh
npm run start
````

You can also run the project through tools like `pm2`, using `/dist/server.js` (after compiling the code) as the entry point for the app.


Now, you're ready to setup and connect your api instance to the frontend of your choosing (you can find the android app [here](https://github.com/afaneca/myfin-android) and the web app [here](https://github.com/afaneca/myfin))!

# Updating
1. Replace the old version of the project files withe the updates ones:
````sh
git pull
````
2. Update the dependencies
````sh
npm install
````
3. Update the DB schema:
````sh
npm run db:deploy
````
4. Restart/reload the app

# Troubleshooting
## Migrating from 4.8.0 and earlier
If you're migrating from a pre-5.0.0 version of the platform, you can keep all your data, by reusing the same DB schema. All you got to do is replace the command in step 5) with this two:
````sh
npx prisma db push --accept-data-loss
````
````sh
npx prisma migrate resolve --applied 0_init
````