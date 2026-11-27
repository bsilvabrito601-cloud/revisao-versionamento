Questão 1 — Ordem de Execução
Você acabou de criar um arquivo index.html no seu projeto e quer enviá-lo para o GitHub.
Escreva os comandos abaixo na ordem correta de execução: 
git push  |  git add index.html  |  git commit -m "Cria pagina inicial.

R:
1) git add index.html (Prepara o arquivo para ser salvo)
2) git commit -m "Cria pagina inicial" (Registra a alteração no histórico local com uma mensagem)
3) git push (Envia os registros locais para o repositório remoto no GitHub)

Questão 2 — Verdadeiro (V) ou Falso (F)
Copie as afirmações para o seu README.md e marque (V) ou (F) em cada uma: 
• ( F  ) O Git e o GitHub são exatamente a mesma coisa. 
• ( F  ) O comando git pull serve para apagar um repositório da nuvem. 
• ( V  ) Trabalhar em branches separadas evita que um erro quebre o código principal ( main ). 
• ( V  ) Uma boa mensagem de commit deve explicar de forma clara o que foi alterado no código.

Questão 3 — Situação Problema (Trabalho em Equipe)
João e Maria estão no mesmo projeto. João alterou o arquivo estilo.css e executou git push .
Maria vai começar a trabalhar agora no computador dela. Qual comando Maria deve rodar
antes de mexer no código para não gerar conflitos? Explique o porquê.

R:
Atualização local: O git pull baixa as alterações mais recentes que João enviou para o repositório remoto (nuvem) e as aplica no computador de Maria.
Prevenção de conflitos: Se Maria começar a editar uma versão desatualizada do estilo.css, as mudanças dela vão se chocar com as de João na hora de enviar o código, gerando conflitos difíceis de resolver manualmente.

Questão 4 — Boas Práticas de Commit
Escreva dois exemplos de mensagens de commit ruins (vagas) e transforme cada uma em uma
mensagem de commit profissional. (Ex: Ruim: "arrumei" → Boa: "Corrige alinhamento do menu no
celular"). 

R:
Exemplo 1:
	 Ruim: "alterações"
     Boa: "Adiciona validação de e-mail no formulário de cadastro"
Exemplo 2:
	 Ruim: "teste"
	 Boa: "Remove código comentado e arquivos temporários da página de contato"

Parte 3: Modelo de Markdown para o seu README.md
# Revisão de Versionamento de Código (Git & GitHub)
**Nome:** Seu Nome Completo | **Turma:** Sua Turma
## 1. Ordem de Execução
1º Comando: `...` → 2º Comando: `...` → 3º Comando: `...`
## 2. Verdadeiro ou Falso
- ( ) O Git e o GitHub são exatamente a mesma coisa.
- ( ) O comando `git pull` serve para apagar um repositório da nuvem.
- ( ) Trabalhar em branches separadas evita que um erro quebre o código principal (`main`).
- ( ) Uma boa mensagem de commit deve explicar de forma clara o que foi alterado no código.
## 3. Situação Problema
**Comando:** `...` | **Justificativa:** Escreva aqui sua explicação...
## 4. Boas Práticas de Commit
- **Exemplo 1:** Ruim: `"..."` → Boa: `"..."`
- **Exemplo 2:** Ruim: `"..."` → Boa: `"..."

R:# Revisão de Versionamento de Código (Git & GitHub)

**Nome:** Seu Nome Completo | **Turma:** Sua Turma

## 1. Ordem de Execução
1º Comando: `git add .` → 2º Comando: `git commit -m "mensagem"` → 3º Comando: `git push`

## 2. Verdadeiro ou Falso
- ( F ) O Git e o GitHub são exatamente a mesma coisa.
- ( F ) O comando `git pull` serve para apagar um repositório da nuvem.
- ( V ) Trabalhar em branches separadas evita que um erro quebre o código principal (`main`).
- ( V ) Uma boa mensagem de commit deve explicar de forma clara o que foi alterado no código.

## 3. Situação Problema
**Comando:** `git checkout -b nova-funcionalidade` *(ou `git switch -c nova-funcionalidade`)* | **Justificativa:** Cria e muda para uma nova branch isolada para desenvolver uma tarefa sem afetar o código estável da branch principal (`main`). *(Obs.: substitua este comando caso a sua atividade tenha apresentado um cenário específico diferente).*

## 4. Boas Práticas de Commit
- **Exemplo 1:** Ruim: `"arrumei o bug"` → Boa: `"fix: corrige validação de e-mail no formulário de login"`
- **Exemplo 2:** Ruim: `"alterações"` → Boa: `"feat: adiciona botão de exportar relatório em PDF"`
