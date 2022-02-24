Welcome to the poli wiki!


# **Poli**

Poli is an easy-to-use SQL reporting application built for SQL lovers!

We take the EulerDB as our back-end database. EulerDB is a high-performance, low-cost, stable and reliable dense database service. Under the condition of ensuring the security and efficiency of data, it supports the retrieval and calculation of cipher text data, and supports common traditional database functions, including equivalent query, Boolean query, aggregation query, range query, fuzzy query and sorting query.

The lexical parsing, syntax parsing, execution plan generation, transaction acid and data storage related to the query task of EulerDB inherit the capabilities of the original database.

EulerDB has the performance of writing millions of time series data in seconds, and provides efficient encryption algorithm, low-cost storage, visual query results and other functions for the original data,

EulerDB introduces the proxy mechanism, which can support the intervention of multiple background databases at the same time. By rewriting the plaintext SQL, encrypt the data and then insert it into the background database

## Requirements

```sh
npm
maven
```

## Installation

### Linux/MacOS

Build
```sh
git clone git@github.com:FancyXun/poli.git
```
You must modify you own [encrypted_db server](https://github.com/FancyXun/EulerDB) address in [web-app/src/config.js](https://github.com/FancyXun/poli/blob/master/web-app/src/config.js)

```sh
cd poli
sh build.sh
```

Start
```sh
cd target
java -jar poli-0.12.2.jar
```

## Get started

Open http://localhost:6688/poli in chrome
## License

## Features
### Login in
### Create datasource
### Create Table
### Insert 
### Select
### Update
### Delete



## MIT License