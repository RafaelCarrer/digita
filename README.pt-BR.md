# Digita

> **Transforme qualquer chat de IA em um programa guiado por menus. Sem escrever prompts — só digitando números.**

🇬🇧 [Read in English](README.md)

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Funciona com](https://img.shields.io/badge/funciona%20com-ChatGPT%20·%20Claude%20·%20Gemini-blue)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0-orange)

---

## O problema

A parte mais difícil de usar IA não é o que ela sabe fazer — é que **a
maioria das pessoas não sabe o que pedir.** A caixa de texto em branco
paralisa. Você sabe que a IA poderia ajudar, mas não sabe o prompt certo,
a ordem certa, nem o que é possível.

## A solução

O Digita é um único prompt que transforma o chat em um **programa guiado**:

```
Interação: Nº 1 / 30
Contexto: Programa iniciado; ainda não sei qual é a tarefa
------------------------------------------

O que você quer fazer?

1 — Escrever ou revisar um texto (e-mail, documento, post...)
2 — Criar algo técnico (código, planilha, apresentação...)
3 — Pesquisar ou aprender sobre um assunto
4 — Planejar algo (viagem, projeto, rotina...)
5 — Analisar um arquivo ou dados que vou enviar
6 — Resolver um problema específico
7 — Outra coisa (explico com minhas palavras)

8 — Ver contexto atual
9 — Atualizar contexto
0 — Nova tarefa

Digite um número:
```

Você digita um número. Ele oferece as próximas opções. Passo a passo, ele
afunila até o resultado — **mostrando possibilidades que você nem sabia
que podia pedir.**

## Comece em 3 passos

1. Copie o prompt: [Português](prompt/digita.pt-BR.md) · [English](prompt/digita.en.md)
2. Cole nas **instruções de um Projeto** (ChatGPT ou Claude) — ou envie
   como primeira mensagem de qualquer chat.
3. Diga o que você quer (ou não diga — ele pergunta). Depois é só digitar
   números.

Sem plugins, sem API, sem configuração. É texto.

## Provado em uma sessão real

Isso não é um conceito. No primeiro teste real, o Digita pegou uma tarefa
de verdade — *"encontrar oportunidades de stickers para vender no
Redbubble"* — e foi do zero a um plano de publicação de 30 dias completo
em **12 interações**, sem o usuário escrever um único prompt.

No meio do caminho, o usuário tentou quebrá-lo de propósito — perguntou
que horas eram em Nova York, e depois quantos dias levaria para ir *a pé*
de Londres a Nova York. O Digita respondeu as duas, e voltou exatamente
ao menu em que estava, com o contexto intacto:

```
Interação: Nº 6 / 30
Contexto: Estratégia de stickers no Redbubble (pausa: hipótese Londres→NY a pé)
------------------------------------------

Divertida essa hipótese 😄 A distância em linha reta é de ~5.570 km. Se
existisse uma ponte mágica sobre o Atlântico [...] uns 139 dias.

De volta ao menu de stickers:

1 — Escolher um nicho de sticker para VOCÊ
2 — Gerar lista de 20+ ideias concretas
[...]
```

📄 **[Leia a sessão completa comentada](demo/demo-stickers.pt-BR.md)**

## Como ele foi desenhado

| Mecânica | Por que existe |
|---|---|
| **Menus numerados, sempre** | O usuário nunca encara uma caixa em branco. Toda resposta termina em escolhas. |
| **Teclas reservadas 8 / 9 / 0** | Fixas em todo menu: ver contexto, atualizar contexto, nova tarefa. As opções de tarefa nunca colidem com elas. |
| **Contador de interações** | Todo cabeçalho mostra `Nº X / 30`. Chats longos ficam lentos e imprecisos — o contador torna visível o invisível. |
| **Troca de chat aos 30** | No limite, o Digita oferece um **bloco de continuação**: um resumo portátil que você cola num chat novo para retomar exatamente de onde parou. |
| **Tolerância a desvios** | Uma pergunta livre nunca quebra o programa. Ele responde e reimprime o menu. |
| **Resumos portáteis** | Toda tarefa concluída termina com um resumo do que você leva — o valor sobrevive mesmo que o chat se perca. |
| **Recomendação de exportar** | Resultados longos são empurrados para fora do chat (documento, planilha) para manter a conversa leve. |

## Personalize

Dois parâmetros no topo do prompt:

- `MAX_OPCOES = 7` — opções de tarefa por passo (8/9/0 ficam reservados)
- `LIMITE_PESO = 30` — quando recomendar a troca para um chat novo

## Perguntas frequentes

**Funciona em qualquer IA?**
Em qualquer LLM de chat que siga bem instruções — testado no Claude;
desenhado para ChatGPT, Claude e Gemini. A melhor experiência é dentro de
um Projeto (o prompt fica ativo em todo chat novo).

**Isso é jailbreak ou truque de persona?**
Não. É um padrão de interface — descoberta guiada por menus. O modelo
mantém todas as capacidades e regras normais.

**Por que menus, na era da conversa?**
Porque caixas eletrônicos, instaladores e menus telefônicos nunca
precisaram de manual. Menus mostram o que é possível. A conversa continua
lá — escreva qualquer coisa livremente, e o Digita trata como contexto.

## Parte de algo maior

O Digita é o primeiro módulo publicado de um projeto maior: um **sistema
operacional de IA** pessoal que vive no seu drive na nuvem e roda em
qualquer LLM. Vem mais por aí.

## Licença

[MIT](LICENSE) — livre para usar, compartilhar e adaptar. Atribuição é
bem-vinda.
