# JosephAI

JosephAI é uma aplicação desenvolvida por Lucas Vital e tem o intuito de ser o assistente de criação de móveis para marceneiros.

Esta feramenta tem as seguintes finalidades:

- Auxiliar marceneiros ou designers de móveis a criar designers e deixar ajuda-los a conceber suas ideias

- Auxiliar na confeção do orçamento dos materiais necessários para construir o móvel

- Estimar o custo de materiais, a arredação e o lucro a partir da dedução de impostos

## Component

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

<pendete>