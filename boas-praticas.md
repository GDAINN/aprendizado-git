# Boas Práticas no Uso do Git e GitHub

Para manter um projeto organizado e facilitar o trabalho em equipe, algumas boas práticas devem ser seguidas ao utilizar Git e GitHub.

## 1. Escrever mensagens claras nos commits
Sempre utilize mensagens de commit descritivas e objetivas. Isso ajuda outros desenvolvedores a entenderem quais alterações foram realizadas no projeto.

Exemplo:
git commit -m "Adiciona arquivo de boas práticas do Git"

## 2. Utilizar branches para novas funcionalidades
Ao desenvolver novas funcionalidades ou corrigir erros, crie uma nova branch. Isso evita afetar diretamente a branch principal do projeto.

Exemplo:
feature/nova-funcionalidade

## 3. Utilizar Pull Requests
Antes de adicionar mudanças à branch principal, utilize Pull Requests. Isso permite revisar o código, discutir alterações e garantir a qualidade do projeto.

## 4. Atualizar o repositório frequentemente
Sempre atualize sua branch local com as alterações mais recentes do repositório remoto para evitar conflitos de código.

Comando:
git pull origin main