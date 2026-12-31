# Criando um Gerador de QR Codes para E-commerces com Node.js

Desafio de projeto da formação **Node.js Fundamentals (DIO)** — Módulo 3 (*Gerenciando Pacotes no Node.js com NPM*).

Kit de utilidades para e-commerce executado diretamente no terminal com **Node.js** e **ECMAScript Modules (`ESM`)**, combinando geração de QR Codes personalizados e geração de senhas configuráveis via variáveis de ambiente.

## Funcionalidades

1. **Gerador de QR Code (`1 - QRCODE`):**
   - Recebe o link do produto via terminal.
   - Permite escolher o formato de exibição: **`1 - NORMAL`** ou **`2 - TERMINAL`** (compacto).
   - Gera o QR Code funcional no terminal usando `qrcode-terminal`.
2. **Gerador de Senhas (`2 - PASSWORD`):**
   - Desenvolvido em JavaScript puro com caracteres permitidos filtrados por variáveis de ambiente (`.env`).
   - Configurável sem alterar o código: letras maiúsculas, minúsculas, números, caracteres especiais e tamanho da senha.

## Dependências

- **`chalk`:** estilização de mensagens no terminal (cores, negrito e itálico).
- **`prompt`:** entrada interativa no terminal com schemas e validação via regex.
- **`qrcode-terminal`:** renderização de QR Codes diretamente no terminal.

## Arquitetura

Organização em camadas:

- **`src/index.js` (Controller):** ponto de entrada que exibe o menu principal, trata erros básicos e direciona o fluxo para o serviço escolhido.
- **`src/prompts-schema/`:** schemas de configuração do `prompt` (`schema-main.js` e `schema-qrcode.js`).
- **`src/services/`:** lógica de cada utilidade isolada por domínio:
  - **`qr-code/`:** `create.js` (dispara o prompt) e `handle.js` (gera o QR Code).
  - **`password/`:** `create.js` (exibe a senha), `handle.js` (sorteia os caracteres) e `utils/permitted-characters.js` (lê `.env` e monta o conjunto permitido).

## Estrutura

```text
├── .env.example
├── .gitignore
├── Dockerfile
├── package.json
├── package-lock.json
├── src/
│   ├── index.js
│   ├── prompts-schema/
│   │   ├── schema-main.js
│   │   └── schema-qrcode.js
│   └── services/
│       ├── password/
│       │   ├── create.js
│       │   ├── handle.js
│       │   └── utils/
│       │       └── permitted-characters.js
│       └── qr-code/
│           ├── create.js
│           └── handle.js
└── README.md
```

## Variáveis de ambiente

Copie `.env.example` para `.env` e ajuste os valores conforme desejar:

```env
UPPERCASE_LETTERS=true
LOWERCASE_LETTERS=true
NUMBERS=true
SPECIAL_CHARACTERS=true
PASSWORD_LENGTH=8
```

## Como executar

Com Node.js instalado localmente:

```bash
npm install
cp .env.example .env
npm start
```

Ou com Docker (Node 26):

```bash
docker build -t qrcode-ecommerce-node .
docker run --rm -it qrcode-ecommerce-node
```

## Referências

- **Instrutor:** Felipe Aguiar — Tech Educator (DIO)
- **Carga horária:** 2 horas | **Nível:** Básico
- **Projeto base (DIO):** [digitalinnovationone/formacao-nodejs/tree/main/projeto-qrcode](https://github.com/digitalinnovationone/formacao-nodejs/tree/main/projeto-qrcode)
