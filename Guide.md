# GUIDE

All questions note [here](https://docs.google.com/spreadsheets/d/1qRWu9mIqaxKNt8I5E0BFoicpNZHotJhyyrwrFugT_c0/edit?usp=sharing)
(create your own page).

## Rust basics

- Must have to know [rust-book](https://doc.rust-lang.org/book/).
- Alternative to rust-book [rust-by-examples](https://doc.rust-lang.org/stable/rust-by-example/).
- [Rust exercises](https://github.com/rust-lang/rustlings/) (look up for exercises directory).
- Usefully videos, recommended by mentor Alexander - [youtube channel](https://www.youtube.com/c/JonGjengset/videos).


## Blockchain basics

- [What Is a Blockchain?](https://www.investopedia.com/terms/b/blockchain.asp)

## Substrate

- [Installation guide](https://docs.substrate.io/v3/getting-started/installation/)
- [Tutorials](https://docs.substrate.io/tutorials/v3/)
  1. [Create your first substrate chain](https://docs.substrate.io/tutorials/v3/create-your-first-substrate-chain/)
  2. [Add the Niks pallet to your Runtime](https://docs.substrate.io/tutorials/v3/add-a-pallet/)
  3. [Start a private nerwork](https://docs.substrate.io/tutorials/v3/private-network/)
  4. [Substrate Kitties workshop](https://docs.substrate.io/tutorials/v3/kitties/pt1/)
- [Key concepts](https://docs.substrate.io/v3/concepts/runtime/)
  - Runtime
  - Extrinsics
  - Account
  - Transaction pool
  - Session keys
  - Weight
  - Execution
  - Off-chain *(Optional)*
- Storages
  - [Theory](https://docs.substrate.io/v3/advanced/storage/)
  - [Api](https://docs.substrate.io/v3/runtime/storage/)

## Other necessary software

Recommend to use Ubuntu

- [Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ru)
- Docker-compose
  ```shell
    sudo apt update
    sudo apt install docker-compose
  ```
- Clion. Can be installed with Ubuntu software.
- [Postgres](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart-ru)
  Also you should change postgres user password to postgres, for this use following comands:
  ```shell
    sudo -u postgres psql
  ```
  ```sql
    ALTER USER postgres WITH PASSWORD 'postgres';
  ```
- DataGrip. Can be installed with Ubuntu software.
