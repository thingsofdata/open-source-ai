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
| `_agents/changelog/AAAA-MM.md` | Precisar saber o que já foi feito |
| `_agents/mcps/README.md` | Precisar de um serviço externo |

Script, pasta e arquivo temporário vão em `_agents/sandbox/`, que não vai para o git. Tire de lá o que precisar ficar.

## Cuidados deste projeto

- Modelo GGUF, `.env` real e contexto de conversa não vão para o git.
- O agente roda sem tela; só o Nó MAIN tem interface.

## Diretrizes da empresa

Resumo do que vale para todos os projetos. Quem define e altera é a Infra, no repo `tiagoassun/__Config-BigTech`. Daqui ele é só leitura.

- **Permissão:** trabalhe em branch própria e leve para `dev` por PR, com liberdade. Para `hml` e `main`, peça antes o ok do Tiago, porque são homologação e produção.
- **Testes:** quando houver código, rode os testes do que mudou durante o trabalho e, antes do PR, a suíte inteira uma vez. Rode de novo só se algo mudar depois. Se algo falhar, diga o que falhou.
- **Pronto:** é o código em HML, no ar em uma URL que a Infra define, testado e aprovado pelo Tiago. Antes disso, diga em que ponto está.
- **Escopo:** faça o que foi pedido. Se notar outra coisa que valha a pena, liste no fim e não mexa.
- **Segredo:** não vai para o git. O valor real fica no servidor.
- **Escrita:** português do Brasil correto, sem emoji, seta Unicode, aspas curvas nem travessão.

## Em caso de dúvida

Consulte a wiki da Infra antes de perguntar: `wiki/README.md` do `__Config-BigTech`. Valem para este projeto todos os temas dela e as regras gerais, que ficam em `_agents/regras/_geral/` do mesmo repo. Se a resposta não estiver lá, peça à Infra.

O que a diretriz não define, o projeto escolhe: linguagem, framework, bibliotecas e ferramentas. As skills, os MCPs e as regras só deste projeto ficam na `_agents` daqui.
