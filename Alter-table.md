```sql
--Modificar definições do campo da tabela
alter table pessoas
modify column profissao varchar(20) not null default ' ';
```

```sql
alter table cursos
add column id int first;

alter table cursos
add primary key (id);

--Apagar uma coluna da tabela
alter table pessoas
drop column profissao;
```

```sql
--Modificar nome do campo da tabela
--Altera as constraints
alter table pessoas
change column profissao prof varchar(20);
```

```sql
--Renomear a tabela para gafanhotos
alter table pessoas
rename to gafanhotos;
```

```sql
--Unique permite a unicidade das linhas
create table if not exists cursos(
nome varchar(30) not null unique,
descricao text,
carga int unsigned,
totalaulas int,
ano year default '2016'
) default charset=utf8;
```