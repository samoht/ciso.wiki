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
Using the executable "worker.native", it has three required arguments, ip:port of master, ip:port of data store, and the opam root directory relative to $HOME where we want the opam build to happen

* With one worker and the default opam root directory scenario:

        opam switch --alias-of=4.01.0 worker
        eval `opam config env`
        opam install ocamlfind
        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 .opam

    :warning: Having a new clean switch with ocamlfind installed is important, or your working switch may be totally messed up

* with multiple workers, suppose we want two workers

        cd
        touch .ci_lock
        export OPAMROOT=$HOME/.worker1
        opam init
        opam install ocmalfind
        export OPAMROOT=$HOME/.worker2
        opam init
        opam install ocamlfind
        unset OPAMROOT

    The command to start the first worker:

        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 .worker1

   For the second worker:

        ./worker.native http://127.0.0.1:8080 http://127.0.0.1:8888 .worker2

Each worker will create its own local data store to save its objects of completed jobs, so by default it will  create a new directory for the local store. By using option `-t`, you can use the current working directory as a temporary test directory. By using option `-f`, clean up the contents in local store.