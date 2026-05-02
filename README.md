# Meu Projeto CI

Projeto simples criado para praticar Build, Automação e Integração Contínua com GitHub Actions.

## Objetivo

Validar automaticamente um projeto Node.js sempre que houver um `push` ou `pull_request` na branch `main`.

## Arquivos principais

- `hello.js`: código principal com a função de saudação.
- `test.js`: testes automatizados do projeto.
- `package.json`: configura o script de teste.
- `.github/workflows/ci.yml`: pipeline de CI do GitHub Actions.

## Como rodar localmente

```bash
npm install
npm test
```

## Como testar o erro intencional da atividade

A atividade pede para ver o pipeline falhar primeiro.

Para fazer isso, substitua temporariamente o conteúdo de `test.js` pelo conteúdo do arquivo:

```text
test-com-erro-intencional.js
```

Depois faça commit e push. O GitHub Actions deverá falhar.

Em seguida, volte o `test.js` para a versão corrigida e faça outro commit. O pipeline deverá passar.

## Funcionalidades do pipeline

O pipeline executa automaticamente:

1. Checkout do código
2. Configuração do Node.js 18
3. Instalação das dependências
4. Execução dos testes com `npm test`

## Resultado esperado

Quando o teste está errado, o CI mostra falha.

Quando o teste está corrigido, o CI fica verde e exibe:

```text
Todos os testes passaram!
```
