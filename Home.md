## How to test it?
### If you want to test the web server with the database...

setup a mongodb account, make a database called users and get a connection key.
set an environment variable to the connection key, it should look something like this
(MONGODB_URI=mongodb+srv://user:[password@users.somedata.mongodb.net](mailto:password@users.somedata.mongodb.net)/")

```shell
cargo run 
```
or if you want to reload on changes
```shell
cargo install cargo-watch
```
then
```shell
cargo watch -x run
```

to test(obviously needs database)
```shell
cargo test
```