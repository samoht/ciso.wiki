:camel: :dromedary_camel: :camel: 

### Build

This project is developed with compiler `4.01.0` and has the following dependencies:
* lwt
* sexplib
* cohttp
* uri
* opam-lib
* irmin
* github
* re
* cmdliner
* nocrypto

To build the system, under the directory ocaml-ci/, just

    make

### Local Test



##### Start a data store:
Using the executable *store_server.native*, suppose we want the data store to listen to the port 8888:

    ./store_server.native http://127.0.0.1:8888

This command will create a new directory for the data store *$HOME/ci-store*, or you can also use the current working directory by giving `-t` option



##### start the master:
Using the executable *master.native*, and the address and port number of data store is a required argument:

    ./master.native http://127.0.0.1:8888

Using the option `-f` to clean up all the objects, unfinished jobs, worker tokens in the data store before starting the master, using option `--ip` and `--port` to specify master's address and port number other than the default ones



##### submit build job:
If master resides with default address and port number, and we want to build *cohttp*

    curl -X POST http://127.0.0.1:8080/package/cohttp



##### start worker:
Using the executable "worker.native", it has three required arguments, ip:port of master, ip:port of data store, and the opam switch within default opam root directory where we want the jobs to be done

* With one worker and the default opam root directory scenario:

        opam switch --alias-of=4.01.0 worker
        eval `opam config env`
        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 worker


* with multiple workers, suppose we want two workers

        opam switch --alias-of=4.01.0 worker1
        opam switch --alias-of=4.01.0 worker2
        opam-switch-eval system

    The command to start the first worker:

        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 worker1

   For the second worker:

        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 worker2

Each worker will create its own local data store to save its objects of completed jobs and objects fetched from data store from previous jobs, the store will be in the directory /worker<id>, <id> will be assigned by the master, by using option `-f`, clean up the contents in local store before start working.