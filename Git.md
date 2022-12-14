# Git
## Branch
* **main:** branch de produção
* **development:** branch de desenvolvimento
* **release:** branch para finalizar o release e tags
* **feature:** branch para novas implementações
* **hotfix:** branch para resolver problemas críticos em produção que não pode esperar novo release

## Processo de Desenvolvimento
### Atualizar branch local
> `git checkout development && git pull`

### Criação de feature
> `git checkout -b feature/<nome_branch>`
***


### Commitar alterações localmente
> `git add .`

### Subir branch remotamente
> `git push -u origin <nome_branch>`

### Realizar merge na branch de desenvolvimento
> `git checkout development && git merge feature/<nome_branch> && git push origin development`


***

## Processo de Geração de Release
### Gerar release e subir remotamente
> `git checkout -b release/v1.0.1 && git push origin release/v1.0.1`

### Gerar tag
> `git tag -a v1.0.1 -m “Release do novo componente”`

### Conferir tag e subir remotamente
> `git show v1.0.1 && git push origin v1.0.1`

### Realizar merge na branch de produção
> `git checkout main && git merge release/v1.0.1`
