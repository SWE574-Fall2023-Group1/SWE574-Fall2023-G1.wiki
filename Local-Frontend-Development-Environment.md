As described in [Task#184](https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/issues/184),<br/>
we want to run npm start, instead of docker compose up everytime,<br/>
so that we will be able to get frontend implementations' results rapidly.

To do so, here are the terminal commands:

```shell
make down
docker compose up db backend -d --build
cd ./backend/frontend
npm install
npm run start

```

Or, simply,

```shell
make local-frontend
```