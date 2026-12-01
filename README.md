# Formulário de Adoção Consciente

Sistema web simples de um formulário com perguntas sobre avaliação responsável de animais de estimação. As repostas enviadas são processadas pelos modelos do gemini e retornam uma avaliação propositiva para o usuário.

O repositório foi separado em cliente e servidor. O servidor serve os arquivos estáticos do cliente e gerencia as requisições.

O sistema está hospedado no Render. A cada 15 minutos de inatividade, ele hiberna.

Teste e espere alguns segundos:

~~~shell
curl -X POST "https://adocao-consciente-r6rv.onrender.com/api/avaliacao" \
      -H "Content-Type: application/json" \
      -d '{
        "respostas": {
          "porte": "pequeno",
          "orcamentoMensal": "entre_150_e_300",
          "cuidadosVeterinarios": "sim",
          "tempoDiario": "entre_2_e_4_horas",
          "moradia": "parcialmente",
          "concordanciaFamiliar": "sim",
          "redeDeApoio": "talvez",
          "compromissoVitalicio": "sim"
        },
        "aceiteTermos": true
      }'
~~~

> Todos os campos devem estar preenchidos e os termos de uso do Gemini devem ser aceitos.

## Execução

Instale as dependências:

~~~shell
npm run install
~~~

Faça o build do cliente e do servidor:

~~~shell
npm run build
~~~

Crie um env para as variáveis de ambiente:

~~~shell
cp .env.example .env
~~~

Preencha as váriaveis de ambiente:

1. Acesse o [Google AI Studio](https://aistudio.google.com/) com a sua conta Google; Entre em [Get API Key](https://aistudio.google.com/api-keys); Crie uma uma chave de API e cole a sequência de caracteres na variável de ambiente `GEMINI_API_KEY`.

2. Acesse a [documentação de modelos do Google AI Studio](https://aistudio.google.com/docs/models) e escolha dentre os modelos listados e atribua o nome à `GEMINI_MODEL`. Recomendo o [gemini-3.8-flash](https://aistudio.google.com/docs/models/gemini-3.8-flash#gemini-38-flash).

3. Defina a porta de execução do backend em `PORT`. Ele servirá os arquivos estáticos e gerenciar as requisições.

4. Defina modo de desenvolvimento em `NODE_ENV`.
