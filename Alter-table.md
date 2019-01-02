--Modificar definições do campo da tabela
alter table pessoas
modify column profissao varchar(20) not null default ' ';

--Modificar nome do campo da tabela
--Altera as constraints
alter table pessoas
change column profissao prof varchar(20);

--Renomear a tabela para gafanhotos
alter table pessoas
rename to gafanhotos;

--Unique permite a unicidade das linhas
create table if not exists