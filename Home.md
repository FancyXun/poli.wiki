Welcome to the poli wiki!


# **Poli**

`Poli` is an easy-to-use SQL reporting application built for SQL lovers!

We take the `EulerDB` as our back-end database. `EulerDB` is a high-performance, low-cost, stable and reliable encrypted database service. Under the condition of ensuring the security and efficiency of data, it supports the retrieval and calculation of cipher text data, and supports common traditional database functions, including equivalent query, Boolean query, aggregation query, range query, fuzzy query and sorting query.

The lexical parsing, syntax parsing, execution plan generation, transaction acid and data storage related to the query task of `EulerDB` inherit the capabilities of the original database.

`EulerDB` has the performance of writing millions of time series data in seconds, and provides efficient encryption algorithm, low-cost storage, visual query results and other functions for the original data,

`EulerDB` introduces the proxy mechanism, which can support the intervention of multiple background databases at the same time. By rewriting the plaintext SQL, encrypt the data and then insert it into the backend database

## Requirements
`Poli` is built using Apache Maven and npm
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


## Features
### Login in

When you log in `Poli` for the first time, you need to change the password.    
We have provided an admin account (password: adminadmin) 

<img width="431" alt="Screen Shot 2022-02-25 at 4 02 31 PM" src="https://user-images.githubusercontent.com/18592060/155678026-4724fc21-1f32-4d17-95d0-d548cce9a676.png">  

### Create datasource   
After logging in, you would see the navigation bar bellow.  

<img width="709" alt="Screen Shot 2022-02-25 at 4 26 10 PM" src="https://user-images.githubusercontent.com/18592060/155681311-46f49764-69e2-4430-b485-dd663e2e1d4b.png">
   
    
We need to add the database address first(including user password, etc.).       


<img width="373" alt="Screen Shot 2022-02-25 at 4 26 26 PM" src="https://user-images.githubusercontent.com/18592060/155681449-250d476f-d8be-401e-a620-e5437d0fb527.png">



### Create Table

It is an encrypted database, so we need to specify which columns need to be encrypted and the encryption function (for example, whether the string type column need support fuzzy query).    
At present, we only support `VARCHAR` and `INT` types. When creating a table, you need to write the correct creating table sql and encrypted columns information in json format 


<img width="577" alt="Screen Shot 2022-02-25 at 4 26 39 PM" src="https://user-images.githubusercontent.com/18592060/155681575-cdbcb9ab-f3e9-492e-825a-52e38f6d03e2.png">

   
example

```sh
create table if not exists test(
         id_card varchar(40), name varchar(20), age int, sex varchar(5),
         score int, nick_name varchar(20), comments varchar(200))
```

```sh
{
  "id_card": {
    "fuzzy": True,
    "arithmetic": False
  },
  "name": {
    "fuzzy": True,
    "arithmetic": False
  },
  "age": {
    "fuzzy": False,
    "arithmetic": False
  }
}
```
In the above example, `id_card`, `name` and `age` would be encrypted in database. When the `fuzzy` is true, it means this column support like command. Now we only support `fuzzy` search in encrypted `VARCHAR` type column. We don't support `arithmetic` yet, so it must be false.   

### SQL command Support
SQL Type                    | Status     | SQL Type            | Status                                                                                                                                           
----------------------------- |------------|---------------------| --------------
**SQL select**                 | ```DONE``` | **SQL limit**      | ```DONE``` 
**SQL distinct**                 | ```DONE``` | **SQL drop**        | ```DONE``` 
**SQL where**                 | ```DONE``` | **SQL create table**          | ```DONE``` 
**SQL and & or**                | ```DONE``` | **SQL count**       | ```DONE``` 
**SQL order by**               | ```DONE``` | **SQL max**         | ```DONE```
**SQL insert**               | ```DONE``` | **SQL min**         | ```DONE``` 
**SQL update**                 | ```DONE``` | **SQL like**        | ```DONE``` 
**SQL delete**                 | ```DONE``` | **SQL join**      | ```DONE``` 
**SQL inner join**                  | ```DONE```  | **SQL right join**    | ```DONE``` 
**SQL left join**                 | ```DONE```       | **--**       | ```DONE``` 

❗ **note**. 
1. The encrypted fuzzy query(`like` command) only supports English characters at present, the length of characters(like or insert) need to be **>=3** when the column needs to be encrypted and fuzzy queried.  
   **Assume this column named id is encrypted and it need to be supported for like statement**.  
   **insert into test(id) values ('dghsghdgsf') ✅**.    
   **insert into test(id) values ('dg')  ❌**.    
   **select * from test where id like "rax%fpb%" ✅**.    
   **select * from test where id like "ra%"  ❌**.
2. `Poli` does not support the batch insert at one time, but you could achieve this through a simple script(python or any others) bellow.   
```sh

db_host = '127.0.0.1'
db = 'points'
user = 'root'
password = '111'
port = 3306

proxy_host = 'localhost'

content = {
    'host': db_host, 'db': db,
    'user': user, 'password': password,
    'port': port
}

table = 'test'
insert_rows = 1000
for i in range(insert_rows):
    query = 'insert into {}(id_card, name, age, sex, score, nick_name, comments) values ( "' + str(
        random.randint(1000000000000000000, 1000000000000000000000000)) + '","' + ''.join(
        random.sample('zyxwvutsrqponmlkjihgfedcba', 10)) + '",' + str(
        random.randint(10000000, 100000000)) + ', "' + ''.join(
        random.sample('fm', 1)) + '",' + str(random.randint(60, 100)) + ',"' + ''.join(
        random.sample('zyxwvutsrqponmlkjihgfedcba', 10)) + '","' + ''.join(
        random.sample('zyxwvutsrqpondgsghgsfgyftuywiecvdbhsbdhgshfdgsgfysgmlkjihgfedcba', 30)) + '")'
    content['query'] = query.format(table)
    json_data = json.dumps(content)
    requests.post('http://{}:8888/query'.format(proxy_host), json_data)


print("-" * 50 + "select test" + "-" * 50)
```

## Online demo
Visit http://47.117.169.27:6688/poli to enjoy it
## License
MIT License