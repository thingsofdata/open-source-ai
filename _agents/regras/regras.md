# Regras do open-source-ai

Gerenciador local de modelos de IA. A interface fala só com um Nó MAIN, e cada máquina que cede GPU ou RAM roda um agente sem tela. Não usa API comercial de chat.

## Comandos

Ainda não há código. Quando houver, escreva aqui como instalar, rodar e testar tudo.

## O que ler, e quando

| Arquivo | Leia quando |
| --- | --- |
| `docs/SPEC.md` e `docs/MVP.md` | Precisar do que o produto faz ou da primeira versão |
| Outros arquivos de `docs/` | Precisar da intenção, do roteiro ou do planejamento |
| `_agents/skills/diario/SKILL.md` | For ler ou escrever no diário |
| `_agents/changelog/` | Precisar saber o que já foi feito. Escolha o relato pelo nome |
| `_agents/mcps/README.md` | Precisar de um serviço externo |

Script, pasta e arquivo temporário vão em `_agents/sandbox/`, que não vai para o git. Tire de lá o que precisar ficar.

## Cuidados deste projeto

- Modelo GGUF, `.env` real e contexto de conversa não vão para o git.
- O agente roda sem tela; só o Nó MAIN tem interface.

## Diretrizes da empresa

Resumo do que vale para todos os projetos. Quem define e altera é a Infra, no repo `tiagoassun/__Config-BigTech`. Daqui ele é só leitura.

- **Permissão:** cada implementação nova tem a própria branch e vai para `dev` por PR, com liberdade. Para `hml`, não espere o ok do Tiago: enquanto o repo não tem código, basta a revisão, e com código, só depois de uma bateria completa de testes. Para `main`, enquanto não há código, basta o ok dele; com código, só depois que ele testar em HML e der o aceite: confira se a `hml` ainda está no commit que ele testou, abra e junte o PR de `hml` para `main`. Servidor, URL e dados de HML e de produção pedem o ok dele antes.
- **Testes:** quando houver código, rode os testes do que mudou durante o trabalho e, antes do PR para `dev`, o teste de dev inteiro uma vez. Rode de novo só se algo mudar depois. Se algo falhar, diga o que falhou. O teste de dev, a bateria de hml e o workflow que escolhe um dos dois em cada PR entram junto com o código, pelos padrões de `testes.md` e `ci_cd_e_deploy.md`, em `wiki/engenharia_de_software/` do `__Config-BigTech`. O deploy automático está desligado: não crie.
- **Revisão:** todo PR, de código ou de documento, menos o de `hml` para `main`, passa antes por um segundo Claude. Abra um subagente que não participou da conversa e diga a ele o repo, a branch, a base e o objetivo, sem a sua conclusão. Ele só lê e procura defeito. Confira cada achado, corrija os defeitos, deixe de fora o que for gosto, rode os testes de novo e devolva ao mesmo revisor, até ele não achar mais defeito. Se na terceira volta ainda sobrar algum, pare e conte ao Tiago. Escreva no PR o que foi achado, o que foi corrigido e o que ficou.
- **Pronto:** é o código em HML, do jeito que vai para produção, no ar em uma URL que a Infra define, testado e aprovado pelo Tiago. Ao avisar, diga onde abrir, o que testar, a versão, o commit da `hml` e o que os testes não conferiram. Antes disso, diga em que ponto está.
- **Escopo:** faça o que foi pedido. Se notar outra coisa que valha a pena, liste no fim e não mexa.
- **Segredo:** não vai para o git. O valor real fica no servidor.
- **Escrita:** português do Brasil correto, sem emoji, seta Unicode, aspas curvas nem travessão.

## Em caso de dúvida

Consulte a wiki da Infra antes de perguntar: `wiki/README.md` do `__Config-BigTech`. Na nuvem, abra com a ferramenta `add_repo`, pedindo leitura de `tiagoassun/__Config-BigTech`; no PC, use o clone. Valem para este projeto todos os temas dela e as regras gerais, que ficam em `_agents/regras/_geral/` do mesmo repo. Se a resposta não estiver lá, peça à Infra.

O que a diretriz não define, o projeto escolhe: linguagem, framework, bibliotecas e ferramentas. As skills, os MCPs e as regras só deste projeto ficam na `_agents` daqui.
