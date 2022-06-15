This repo provides a minimal smart-contract implementation based on [HotStuff](https://github.com/asonnino/hotstuff) consensus protocol and [Move virtual machine](https://github.com/diem/move). The codebase has not been designed to run in production but uses real cryptography ([dalek](https://doc.dalek.rs/ed25519_dalek)), networking ([tokio](https://docs.rs/tokio)), and storage ([rocksdb](https://docs.rs/rocksdb)).

This wiki documents provides a step-by-step tutorial on how to benchmark it. It also explains how to parametrize and run benchmarks, and how to read and interpret the results.

For an explanation of the architecture, please refer to the [project report](https://github.com/yanickpauloamaro/hotcrypto/blob/main/Towards_efficient_and_safe_blockchain.pdf)

* Benchmarks
  * [Install](https://github.com/yanickpauloamaro/hotcrypto/wiki/Install)
  * [Local Benchmarks](https://github.com/yanickpauloamaro/hotcrypto/wiki/Local-Benchmarks)
  * [AWS Benchmarks](https://github.com/yanickpauloamaro/hotcrypto/wiki/AWS-Benchmarks)
  * [Interpreting the Results](https://github.com/yanickpauloamaro/hotcrypto/wiki/Interpreting-the-Results)