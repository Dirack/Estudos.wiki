```sql
--definir conjunto de caracteres padrão do SQL como utf-8
create database exemplo
default character set utf8
default collate utf8_general_ci;
```

* Exportar dump pelo terminal: 

```shell
mysqldump -uroot -p1234 nomedobanco > nomedobanco.sql
```

* Importar dump pelo terminal: 

```shell
mysql -uroot -psenha123 nomedobanco < nomedobanco.sql
```

select * from tabela where campo='P_P%';

select distinct nacionalidade from cadastro
order by nacionalidade;

select count(*) from estudos; --quantas linhas

select max(score) from estudos;
select min(score) from estudos;
select sum(score) from estudos;
select avg(score) from estudos;

Abra o prompt ou terminal (Linux/Unix) e digite o seguinte comando:

 
```shell
shell> mysqldump -u <usuario> -p<senha> mysql > mysql.sql
```

O comando acima, copia o banco de dados mysql para o diretório raiz do usuário atual do sistema operacional.

