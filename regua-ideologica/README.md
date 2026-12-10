# Questionário de Orientação Política e Ideológica — Régua Ideológica

## Link para compartilhar no WhatsApp

https://icaros1965.github.io/questionario-politico/regua-ideologica/

É só copiar esse link e colar no WhatsApp. Quem abrir o link responde às 25 perguntas no celular e vê o resultado na hora.

## O que é a régua ideológica

Ao final, cada participante recebe uma pontuação de **-100 a +100** e uma classificação:

- **Até -60: Esquerda**
- **-59 a -20: Centro-esquerda**
- **-19 a +19: Centro**
- **+20 a +59: Centro-direita**
- **+60 ou mais: Direita**

Como a pontuação é calculada: cada alternativa vale A = -2, B = -1, C = +1 e D = +2. A pontuação é a média desses valores dividida por 2 e multiplicada por 100, arredondada.

A página também mostra o perfil por dimensão (economia, costumes e direitos, segurança, democracia, trabalho, serviços públicos, meio ambiente, imigração, política externa, corrupção e mudança política), com os mesmos rótulos do questionário original.

## As perguntas são as mesmas?

Sim. As 25 perguntas e as alternativas são as mesmas do arquivo original `questionario_politico_ideologico-2.html`, na raiz deste repositório. Nada foi alterado no texto das perguntas nem das opções. O que mudou foi a forma de apresentar o resultado: foi acrescentada a régua ideológica única, com pontuação e classificação.

## Banco de dados das respostas

**Atenção: o salvamento automático ainda não está ativo.**

No arquivo `index.html`, no início do script, existe esta configuração:

```js
const SHEET_ENDPOINT = "";
```

Enquanto ela estiver vazia, a página **não envia** as respostas para nenhum banco de dados. Após responder, o participante vê um aviso claro sobre isso e pode:

1. Baixar as próprias respostas em CSV; ou
2. Compartilhar o resultado no WhatsApp.

Para ativar o banco de dados, é preciso conectar uma planilha Google / Google Forms e preencher `SHEET_ENDPOINT` com a URL do formulário (formResponse) ou do Apps Script ligado à planilha de Ivan. Só depois dessa conexão cada resposta passará a ser registrada automaticamente em um lugar que Ivan possa acessar.

## Privacidade (LGPD)

Opinião política é dado pessoal sensível segundo a LGPD. A página pede consentimento explícito antes de calcular o resultado. Quando a coleta central estiver ativa, as respostas serão armazenadas na planilha Google de Ivan, responsável pelo questionário.

## Arquivos desta pasta

- `index.html` — a nova versão do questionário, com a régua ideológica.
- `README.md` — este documento.
