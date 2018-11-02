1. [install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
2. [install Docker-Compose](https://docs.docker.com/compose/install/)
2. `git clone https://github.com/yeg-relief/deploy.git`
3. `cd deploy`
4. make `.env` file
    * consult `.env.sample` for guidance
5. `souce .env`
6. `docker-compose up --build -d`
7. login to `/admin/data` section of application via web interface.
8. click `initialize` button -- this will scaffold the `schema`s for `elasticsearch` indices. 
9 (optional). If you have a datafile you can upload it in the `upload` section of `admin/data`
    * note: data is not validated in anyway. 🤞 