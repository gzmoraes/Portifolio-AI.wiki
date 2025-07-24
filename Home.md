# Portifolio-AI wiki!

**Info:** A wiki desse repositório é focada em guardar as especificações e lógica de cada elemento do projeto. com o objetivo de criar uma boa base de referência para futuros projetos.

## Estrutura do repositírio

Portifolio-AI/ <br/>
 ├── `aiBrain.md` <br/>
 ├── `main.py` <br/>
 └── `requirements.txt`

## Estrutura e lógica do `main.py`

### 1. **Configuração e Inicialização**

O código começa com a importação de módulos essenciais:
- `os` para manipulação de variáveis de ambiente.
- `openai` para interação com modelos de linguagem.
- `dotenv` para carregar variáveis do arquivo `.env`.
- `json` para manipulação de dados no formato JSON.

Ele carrega as variáveis de ambiente (especialmente o `API_TOKEN`) e define os parâmetros do modelo a ser usado (endpoint e nome do modelo).

```python
load_dotenv(override=True)
API_TOKEN = os.getenv("API_TOKEN")  
endpoint = "https://models.github.ai/inference"
model = "openai/gpt-4.1"
client = OpenAI(base_url=endpoint, api_key=API_TOKEN)
```

Em seguida, carrega o conteúdo do arquivo `aiBrain.md`, que serve como “cérebro”/instrução de sistema para a IA — explicando como ela deve responder e quais funções/contextos pode usar.

```python
with open("aiBrain.md", "r", encoding="utf-8") as file:
    BRAIN = file.read()
```

### 2. **Memória da Conversa**

O sistema utiliza uma lista chamada `memory` para armazenar todo o histórico de interações entre usuário e assistente, permitindo conversas contextuais.

```python
memory = []
```

### 3. **Função `ai_request()`**

Esta função envia o histórico da conversa junto com as instruções do sistema (`BRAIN`) para o modelo de IA, utilizando a API do OpenAI.

- O prompt do sistema é o conteúdo de `BRAIN`.
- O histórico da conversa é passado junto, permitindo contexto.
- Os parâmetros de criatividade (`temperature` e `top_p`) são ajustados.
- O modelo retorna uma resposta, que deve estar em formato JSON (obrigação definida em `aiBrain.md`).

```python
def ai_request(memory: list):
    response = client.chat.completions.create(
        messages=[
            {
                "role": "system",
                "content": BRAIN,  
            },
            *memory
        ],
        temperature=1,
        top_p=1,
        model=model
    )
    json_response = json.loads(response.choices[0].message.content)
    return json_response
```

### 4. **Função `ai_conversation()`**

Esta função gerencia o fluxo da conversa:
- Adiciona o prompt do usuário à memória.
- Chama `ai_request()` para obter a resposta da IA.
- Extrai `"response"` (texto da IA) e `"function"` (contexto/função da resposta).
- Adiciona a resposta da IA à memória.
- Retorna o texto da resposta e a função/contexto identificado.

```python
def ai_conversation(prompt):
    memory.append({
        "role": "user",
        "content": prompt
    })

    json_response = ai_request(memory)
    ai_response = json_response["response"]
    ai_function = json_response["function"]
    
    memory.append({
        "role": "assistant",
        "content": ai_response
    })

    return (ai_response, ai_function)
```

### 5. **Loop Principal**

O programa entra em um loop infinito onde:
- Recebe a entrada do usuário.
- Chama `ai_conversation(prompt)` para processar a mensagem.
- Exibe a resposta da IA.

```python
while True:
    prompt = input("\nVocê: ")
    ai_response, ai_function = ai_conversation(prompt)
    print(f"\nIA: {ai_response}")
```

---

## 6. **Elementos do “Cérebro” da IA (`aiBrain.md`)**

O arquivo `aiBrain.md` instrui o modelo a SEMPRE responder no seguinte formato JSON:

```json
{
    "function": "nome_da_funcao",
    "response": "sua resposta aqui"
}
```
- `"function"` deve indicar o contexto da resposta, como “sobre”, “ajuda”, “culinaria”, etc., conforme a lista de funções/contextos definida dentro do arquivo.
- Se não houver função adequada, deve retornar `"function": "none"`.

---

## **Resumo da Lógica do Algoritmo**

1. O usuário envia um prompt.
2. O prompt é adicionado ao histórico.
3. O sistema monta um pedido para o modelo de linguagem, incluindo as instruções do sistema (`aiBrain.md`) e todo o histórico de conversa.
4. O modelo responde em JSON, dizendo qual função/contexto está sendo tratado e qual é a resposta textual.
5. O sistema mostra a resposta ao usuário e armazena o diálogo para contexto futuro.

---

## **Destaques e Características**

- **Contextualização:** O histórico permite conversas mais naturais e contextuais.
- **Respostas formatadas:** O modelo é instruído a responder sempre em JSON, facilitando parsing e extensibilidade.
- **Multi-contexto:** O sistema pode lidar com diferentes assuntos (tecnologia, culinária, saúde, etc.), identificando o contexto automaticamente.
- **Customização fácil:** Adicionar novos contextos ou funções é simples, basta editar o arquivo `aiBrain.md`.