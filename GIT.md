# Versionamento de código com GIT
>Resumo dos principais comandos do Git para rápida iniciação _(quick start)_

### Configurando o GIT

```shell
git config --global user.name "Nome do Usuário"

git config --gloal user.email "rodolfo_profissional@hotmail.com"

git config --list # Exibir lista de variáveis configuradas
```


### Resetando os commits feitos

* Reset suave (Retorna os arquivos para a stagged area)

```shell
git reset --soft <commit>
```


* Reset misto (Retorna os arquivos para antes da stagged area)

```shell
git reset --mixed <commit>
```
* Reset forte (Apaga o commit atual e retorna para o penúltimo commit)

```shell
git reset --hard <commit>
```
* Retornar versão anterior de um arquivo
```shell
git checkout HEAD -- <file>
```

### Remover branch

* Remover branch no repositório remoto

```shell
git branch :<branch>
```
* Remover branch no repositório local

```shell
git branch -D <branch>
```

### Repositórios remotos

```shell
git remote -v
```

```shell
git remote add origin https://github.com/Dirack/<pasta repositório>.git
```



