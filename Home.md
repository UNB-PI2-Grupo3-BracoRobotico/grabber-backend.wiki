Welcome to the grabber-backend wiki!


# FAQ - Perguntas Frequentes

## Docker

### Como eu entro no terminal do container docker?

Primeiro saiba quais containers estão rodando no seu pc, para isto execute: 

```
docker ps
```

Veja o nome do container que está sendo executado e execute:

```
docker exec -it { SUBSTITUA AQUI O NOME DO CONTAINER SEM "{" e "}" } /bin/bash
```

exemplo:
```
docker exec -it grabber-backend-order-manager-1 /bin/bash
```

## Python

### Como executo os testes?

**Dentro do terminal do container python**, execute na pasta raíz do repositório:

```
pytest
```

isso irá executar os testes que estão na pasta `grabber_backend/tests`.
Lembre se que para o `pytest` identififcar os arquivos de teste, eles devem começar ou terminar com `test` no nome do arquivo.

### Como corrigir lint?

**Dentro do terminal do container python**, execute:

```
black .
```
