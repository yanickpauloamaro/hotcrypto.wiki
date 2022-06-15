You first need to [install Rust](https://www.rust-lang.org/tools/install), make sure that you are running at least the version 1.48 (if you aren't you can update it running `rustup update`). You can then clone the repo and compile the codebase:
```
$ git clone https://github.com/yanickpauloamaro/hotcrypto.git
$ cd hotcrypto
$ cargo build
```

### Test your installation
To test your installation, you can run the unit tests with `cargo test` and quickly deploy a testbed on your local machine:
```
$ cargo run --bin node -- -vvv deploy --nodes 4
```
This commands deploys a testbed of 4 nodes but no clients, so the nodes run creating empty blocks. You can stop them pressing `ctr + C` (be ready, they run very fast and print many logs to stdout).


### Install the dependencies to run benchmarks
This project is written in Rust, but all benchmarking scripts are written in Python and run with [Fabric](http://www.fabfile.org/). You can install the python dependencies using the `requirements.txt` file from the [hotcrypto/benchmark](https://github.com/yanickpauloamaro/hotcrypto/tree/main/benchmark) folder:
```
$ cd hotcrypto/benchmark
$ pip install -r requirements.txt
```
You also need to install Clang (required by rocksdb) and [tmux](https://linuxize.com/post/getting-started-with-tmux/#installing-tmux) (which is used to run all nodes and clients in the background). The [next section](https://github.com/yanickpauloamaro/hotcrypto/wiki/Local-Benchmarks) explains how to run a benchmark on your local machine.