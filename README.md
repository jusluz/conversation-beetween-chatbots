# Conversation Between Chatbots

Projeto experimental que simula uma conversa entre três modelos de linguagem:

- **Groq**: inferência via API.
- **OpenRouter**: inferência via API.
- **Ollama**: modelo executado localmente.

A demonstração está no notebook `src/conversation_beetween_chatbots/convertation.ipynb`. Nele, cada modelo recebe um perfil próprio e é chamado em sequência por cinco ciclos. Os históricos são mantidos em listas separadas; cada chamada não recebe necessariamente as respostas de todos os outros modelos.

## Requisitos

- Python 3.13.9 (versão definida em `.python-version`).
- [`uv`](https://docs.astral.sh/uv/).
- Chaves de API para Groq e OpenRouter.
- [Ollama](https://ollama.com/) instalado e em execução para usar o modelo local.
- JupyterLab e `ipykernel` para abrir e executar o notebook.

## Configuração

Instale as dependências do projeto e as ferramentas do notebook:

```bash
uv sync
uv add --dev jupyterlab ipykernel
```

Crie um arquivo `.env` na raiz do projeto:

```dotenv
GROQ_API_KEY=sua-chave-groq
OPENROUTER_API_KEY=sua-chave-openrouter
```

O `.env` está no `.gitignore`; não publique nem compartilhe suas chaves. O Ollama local usa um valor de API fictício compatível com a biblioteca OpenAI, portanto não precisa de `OLLAMA_API_KEY` nesta configuração.

Baixe o modelo local usado pelo notebook e confirme que o serviço Ollama está ativo:

```bash
ollama pull qwen3:4b
```

Os identificadores dos modelos estão definidos no próprio notebook (`groq_model`, `openrouter_model` e `ollama_model`). Atualize-os se escolher outros modelos disponíveis nos provedores.

## Executar

Inicie o JupyterLab:

```bash
uv run jupyter lab
```

Abra `src/conversation_beetween_chatbots/convertation.ipynb`, selecione o ambiente virtual do projeto como kernel e execute as células na ordem. Groq e OpenRouter dependem de acesso à internet, credenciais válidas e limites/cotas disponíveis. Os modelos gratuitos e sua disponibilidade podem mudar; chamadas de API podem estar sujeitas a limites ou cobrança. O Ollama executa localmente, mas requer recursos da máquina e o download do modelo.

## Observações

O comando `conversation-beetween-chatbots` definido no projeto ainda é apenas um ponto de entrada de exemplo que imprime uma saudação. A demonstração funcional de conversa está no notebook.
