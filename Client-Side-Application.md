# screenerClient

![screener client architecture](https://raw.githubusercontent.com/yeg-relief/design/master/pictures/screenerClient-arch.png)

# quickstart
1. clone the [screenerClient repo](https://github.com/yeg-relief/screenerClient)
2. `npm install`
3. `npm run start`

# technologies

* node and npm
* Angular v4
* rxjs v5
* Angular reactive forms

# notes

* during development it expects the [api-server](https://github.com/yeg-relief/api-server) to be running on `localhost:300`
    * the development server will proxy `/api/*` and `/protected/*` http requests to `localhost:3000`.

# possible improvements

* write tests
* general refactoring
* seperate the `admin` and `user` modules into two seperate applications
* make it a progressive web application
