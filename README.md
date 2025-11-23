# Gerador de Base de Conhecimento (Gemini)

Cria e expande automaticamente uma base de conhecimento em JSON adicionando, em cada execução, 25 novas entradas únicas sobre conceitos de neurociência aplicados à rotina do desenvolvedor. O script usa a API Gemini para gerar conteúdo estruturado, valida o JSON retornado e mescla o resultado com o arquivo local [baseDeConhecimento.json](baseDeConhecimento.json).

O que ele faz (resumido)
- Gera exatamente 25 novas entradas em formato JSON por execução (valor definido na constante [`TOTAL_ITEMS`](generateKnowledge.js)).
- Evita (ou tenta evitar) repetir conceitos já presentes na base, incluindo os nomes existentes no prompt.
- Valida a resposta garantindo que seja um ARRAY com exatamente 25 objetos.
- Realiza tentativas com backoff exponencial em caso de falhas de rede ou API.
- Sobrepõe o arquivo [baseDeConhecimento.json](baseDeConhecimento.json) com a base combinada (antiga + novas entradas).
- Função de geração: [`generateNewKnowledge`](generateKnowledge.js). Fluxo principal: [`main`](generateKnowledge.js).

Observações importantes do código atual
- O script principal é [generateKnowledge.js](generateKnowledge.js) e faz a chamada à API Gemini usando a variável de ambiente GEMINI_API_KEY.
- O prompt envia um schema JSON esperado (array de objetos com propriedades: titulo, categoria, descricao, aplicacao, tags).

Pré-requisitos
- Node.js instalado (v16+ recomendado).
- Chave da Gemini API.

Como executar

1. Instale dependências:

```sh
   npm install
```

2. Crie um arquivo `.env` na raiz com:
   GEMINI_API_KEY="SUA_CHAVE_AQUI"

3. Execute:

```sh
   npm start
```

O que esperar
- Ao finalizar, o arquivo `baseDeConhecimento.json` será atualizado com as entradas antigas + 25 novas geradas.
- Logs no console informam sucesso, número de itens e possíveis erros.

Onde ajustar comportamento
- Para alterar a quantidade gerada, edite a constante `TOTAL_ITEMS` em [gerador.js](gerador.js) (`TOTAL_ITEMS`).
- Função responsável pela geração: [`generateNewKnowledge`](gerador.js).
- Fluxo principal: [`main`](gerador.js).

Arquivos principais
- [generateKnowledge.js](generateKnowledge.js) — script principal que chama a API e atualiza a base.
- [baseDeConhecimento.json](baseDeConhecimento.json) — arquivo de dados que será atualizado.
- [package.json](package.json) — configuração do projeto e script de start.
- Crie [.env](.env) na raiz com a variável GEMINI_API_KEY.

Avisos rápidos
- O arquivo `baseDeConhecimento.json` será sobrescrito ao final do processo.
- Verifique limites e custos da API Gemini antes de executar em escala.
