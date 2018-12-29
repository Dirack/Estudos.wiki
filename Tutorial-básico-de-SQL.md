# MySQL e bancos de dados SQL

> Bancos de dados são conjuntos de tabelas

> Tabelas são conjuntos de registros

> registros são formados por campos

> Todos armazenados em /var/lib/mysql

* Criar um banco de dados SQL, que é um "container" de tabelas:

```sql
--Isso é um comentário
/*
Isso é um
comentário
de múltiplas linhas
*/
create database nome;
```
* Dentro dos bancos de dados criam-se tabelas para armazenar registros:

```sql

--criar tabela SQL
create table pessoas(
nome varchar(30),
idade tinyint,
sexo char(1),
peso float,
altura float,
nacionalidade varchar(20)
);

```
* Os comandos de visualização do mysql são os seguintes:

```sql

show databases; -- Mostrar bancos de dados na máquina

use cadastro; -- Escolher um banco de dados específico, chamado 'cadastro'

status; -- Exibir qual banco de dados atual

show tables; -- Mostrar as tabelas do banco de dados atual 

describe pessoas; -- Descrever a tabela pessoas

select * from pessoas; -- Ver registros na tabela pessoas
```

* Para apagar um banco de dados é simples, basta utilizar o comando _drop_:

```sql
drop database exemplo;
```