# JosephAI

JosephAI é uma aplicação desenvolvida por Lucas Vital e tem o intuito de ser o assistente de criação de móveis para marceneiros.

Esta feramenta tem as seguintes finalidades:

- Auxiliar marceneiros ou designers de móveis a criar designers e deixar ajuda-los a conceber suas ideias

- Auxiliar na confeção do orçamento dos materiais necessários para construir o móvel

- Estimar o custo de materiais, a arredação e o lucro a partir da dedução de impostos

## Design Arquitetural

### View 
Componente resposável pela interface gráfica onde usuário interage directamente com aplicação.

### Agents API

Component responsável por fornecer inteção com cada um dos agentes. 

Esse componente será composto pelos seguintes  serviços

- InputHandler - Vai tratatar tudo que diz respeito ao fluxo de tratamento e validação das entradas
- Model3DGenerator - Trata de todo o fluxo que diz respeito à geração do modelo 3D do móvel
- AssetsCostEstimator - Trata de todo o fluxo de estimação dos custos dos materiais
- Pricing - Trata de tudo que diz respeito à estimação do preço de serviço de impostos e cálculo de lucro


#### Agents
Sub-component responsável por prover os agentes para a aplicação.


## Diagrama Lógico do Agents API

```mermaid
flowchart TD
    subgraph InputHandler[InputHandler]
        S((Start))
        S -->|Texto| HT[Harmonização texto]:::ia
        S -->|Áudio| CA[Converte áudio para texto]:::ia --> HA[Harmonização texto]:::ia
        S -->|Imagem AutoCAD| EX[Extração de informações da planta do móvel]:::ia --> HI[Harmonização texto]:::ia
        HT & HA & HI --> V[Validação inputs]
        V --> IOK{Inputs OK?}
        IOK -->|Não| S
        IOK -->|Sim| C[Compilação do texto de input final]:::ia
        C --> U1{OK usuário?}
        U1 -->|Não| E1([Usuário edita o texto])
    end

    subgraph Model3DGenerator[Model3DGenerator]
        G[Geração de código Python com PyVista]:::ia --> T[Testa se o código roda]
        T --> F{Código funcionando?}
        F -->|Não| COR[Correção do código]:::ia --> T
        F -->|Sim| M[Exibir modelo 3D interativo]
        M --> SOK([Solicitar OK do usuário]) --> U2{OK usuário?}
        U2 -->|Não| E2([Usuário edita o texto])
        E2 -->|Texto editado| G
    end

    subgraph AssetsCostEstimator[AssetsCostEstimator]
        Q[Gerar consulta à base de materiais]:::ia --> O[Obtém valores dos materiais]
        O <--> DB[(Base de preços de materiais)]
        O --> CC[Cálculo do custo de materiais]
    end

    subgraph Pricing[Pricing]
        IF([Solicitar inputs fiscais]) --> CI[Cálculo de impostos] --> OUT[Exibir outputs finais]
    end

    U1 -->|Sim| G
    E1 -->|Texto editado| G
    U2 -->|Sim| Q
    CC --> IF

    classDef ia fill:#2a1466,stroke:#6d4aff,color:#fff
```

## Diagrama Architectural da Aplicação

# Arquitetura do sistema

```mermaid
flowchart LR
    user([Usuário])

    subgraph c1[Docker Compose]
        view["View<br/>Python + Streamlit"]
    end

    subgraph c2[Docker Compose]
        api["AgentsAPI<br/>Python + LangChain"]
    end

    db[("PostgreSQL<br/>Preços de materiais")]
    receita["API Receita"]
    claude["API Claude"]

    user <-->|HTTPS| view
    view -->|REST/JSON| api
    api <-->|SQL| db
    api <-->|consulta CNPJ| receita
    api <-->|prompts e tool calls| claude
```

## Componentes

Clique em cada item para ver os detalhes.

<details>
<summary><b>View</b></summary>

Interface web em Streamlit. Recebe os pedidos do usuário e os envia para a AgentsAPI. Não acessa o banco nem APIs externas.
</details>

<details>
<summary><b>AgentsAPI</b></summary>

Orquestra o agente com LangChain e concentra o acesso ao banco, à Receita e ao Claude.
</details>

<details>
<summary><b>PostgreSQL</b></summary>

Guarda os preços dos materiais.
</details>

<details>
<summary><b>API Receita</b></summary>

Serviço externo consultado pela AgentsAPI.
</details>

<details>
<summary><b>API Claude</b></summary>

Modelo de linguagem usado pelo agente.
</details>

## Fluxo de uma requisição

O diagrama mostra um fluxo típico. A ordem das consultas depende do que o agente decidir.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant V as View
    participant A as AgentsAPI
    participant C as API Claude
    participant D as PostgreSQL
    participant R as API Receita
 
    U->>V: Envia texto ou áudio e a planta
    V->>A: API Request (geração do modelo 3D)
    opt Entrada em áudio
        A->>A: Transcreve o áudio
    end
 
    Note over A,C: 1. Geração do ambiente
    A->>C: Texto e planta
    C-->>A: Descrição do ambiente 3D
 
    Note over A,C: 2. Extração
    A->>C: Extrair medidas e materiais dos inputs
    C-->>A: Medidas e materiais
 
    Note over A,D: 3. Preços
    A->>D: Consulta preço dos materiais
    D-->>A: Preços unitários
 
    Note over A: 4. Custo dos materiais
    A->>A: Calcula o valor dos materiais
 
    Note over U,A: 5. Preço do serviço
    A-->>V: Ambiente 3D e custo dos materiais
    V-->>U: Solicita o preço do marceneiro
    U->>V: Informa o preço do serviço
    V->>A: API Request (preço do serviço)
 
    Note over A,R: 6. Impostos
    A->>R: Consulta alíquotas
    R-->>A: Alíquotas
 
    Note over A: 7. Fechamento
    A->>A: Calcula impostos, preço total e margem de lucro
    A-->>V: Response (orçamento)
    V-->>U: Exibe o resultado
```