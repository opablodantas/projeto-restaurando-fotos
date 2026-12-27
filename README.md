# projeto-restaurando-fotos

Projeto particular que restaura fotos antigas, do tempo das câmeras de filme, para que as lembranças das famílias não se percam. A restauração é gratuita e o projeto vive de doações de qualquer valor.

> **Situação:** os fluxos abaixo descrevem como o produto deve funcionar. Eles foram desenhados e testados em um protótipo navegável, e ainda não foram implementados neste repositório.

## Fluxos

1. [Cadastro e login](#fluxo-1-cadastro-e-login)
2. [Do envio à entrega das fotos](#fluxo-2-do-envio-à-entrega-das-fotos)
3. [Doação](#fluxo-3-doação)

O que ainda falta definir está em [Decisões em aberto](#decisões-em-aberto).

### Quem participa

| Participante | Papel |
|---|---|
| **Pessoa** | Cria a conta, envia as fotos, acompanha a fila e doa, se quiser |
| **Site** | Registra contas, pedidos e doações, e calcula a vez na fila |
| **Google Drive** | Guarda as fotos de cada pedido em uma pasta própria |
| **Responsável** | Restaura as fotos, devolve o resultado e confere as doações |

### Fluxo 1: cadastro e login

Para enviar fotos é preciso ter conta. Para doar, não.

```mermaid
flowchart TD
    A["Pessoa toca em Enviar fotos ou em Entrar"] --> B{"Já tem conta?"}
    B -- Não --> C["Informa nome completo, e-mail e senha"]
    C --> D["Escolhe receber as fotos por WhatsApp ou e-mail"]
    D --> F["Site confere os dados e abre a conta"]
    B -- Sim --> E["Digita e-mail e senha"]
    E --> F
    F --> G["Minha conta mostra pedidos, situação, vez na fila e doações"]
    G --> H["Envio de novas fotos liberado"]
```

**Dados do cadastro**

| Campo | Obrigatório | Regra |
|---|---|---|
| Nome completo | Sim | Pelo menos nome e sobrenome |
| E-mail | Sim | Uma conta por e-mail |
| Senha | Sim | Mínimo de 8 letras ou números |
| Como receber as fotos | Sim | WhatsApp ou e-mail |
| WhatsApp com DDD | Só se escolher WhatsApp | Usado apenas para devolver as fotos |
| Aceite do uso dos dados | Sim | Dados usados só para restaurar e devolver as fotos |

**Regras**

- Quem tocou em "Enviar fotos" segue direto para o envio depois de criar a conta ou entrar.
- A pessoa pode trocar entre WhatsApp e e-mail quando quiser. A troca vale também para os pedidos ainda não entregues.
- A tela de entrada é a mesma para todos. A conta do responsável abre o painel, e as demais abrem Minha conta.

### Fluxo 2: do envio à entrega das fotos

```mermaid
sequenceDiagram
    actor P as Pessoa
    participant S as Site
    participant D as Google Drive
    actor R as Responsável
    P->>S: Anexa uma ou mais fotos e um recado opcional
    P->>S: Autoriza o uso e confirma o envio
    S->>S: Cria 1 pedido com ID e data
    S->>D: Guarda as fotos na pasta do pedido
    S->>S: Calcula a vez na fila
    S-->>P: Mostra o ID e a vez, também em Minha conta
    S-->>R: Mostra o pedido novo no painel
    R->>S: Marca como Restaurando
    R->>D: Abre a pasta e restaura as fotos
    R->>P: Devolve as fotos por WhatsApp ou e-mail
    R->>S: Marca como Entregue
    S->>S: A fila anda uma posição
    S-->>P: Libera o download em Minha conta
```

**Regras**

- Todas as fotos confirmadas juntas formam **um único pedido**.
- O ID é sequencial, com 4 dígitos. A pasta no Drive usa ID e data de envio: `0013_2026-12-27`.
- A fila segue a **ordem de chegada**. A vez é a quantidade de pedidos em aberto na frente, mais um. Pedidos em aberto são os que estão "Na fila" ou "Restaurando".
- Formatos aceitos: JPG, PNG, WEBP e BMP.
- Também é possível consultar a vez só com o número do pedido, sem entrar na conta. Essa consulta não mostra o nome da pessoa.

**Situações do pedido**

| Situação | O que significa | Próxima situação |
|---|---|---|
| Na fila | Fotos recebidas, aguardando a vez | Restaurando ou Cancelado |
| Restaurando | O responsável começou o trabalho | Entregue |
| Entregue | Fotos devolvidas e disponíveis para baixar | Nenhuma |
| Cancelado | A pessoa cancelou enquanto estava na fila. As fotos são apagadas | Nenhuma |

### Fluxo 3: doação

```mermaid
sequenceDiagram
    actor P as Pessoa
    participant S as Site
    actor R as Responsável
    P->>S: Toca em Apoiar o projeto
    P->>S: Escolhe ou escreve qualquer valor
    S-->>P: Mostra o Pix com o valor escolhido
    P->>P: Paga no aplicativo do banco
    P->>S: Toca em Já fiz o Pix
    S->>S: Registra a doação como A conferir
    S-->>P: Mostra o agradecimento
    S-->>R: Mostra a doação no painel
    R->>R: Confere o Pix no extrato
    R->>S: Confirma a doação
    S->>S: Soma no total e no histórico de quem doou
```

**Regras**

- A doação é opcional e **não muda o lugar na fila**.
- É possível doar sem conta e sem enviar fotos. Sem nome, a doação aparece como anônima.
- A doação feita logo após um envio fica ligada àquele pedido.
- O total doado soma apenas as doações **confirmadas**. As demais aparecem como "A conferir".

### Decisões em aberto

- [ ] Entrar com senha ou com um código enviado por e-mail, mais simples para o público idoso.
- [ ] Confirmar o e-mail ou o WhatsApp no cadastro, para as fotos não irem para a pessoa errada.
- [ ] Como a pessoa exclui a conta e as fotos (LGPD).
- [ ] Limite de fotos por pedido, conforme o custo da restauração.
- [ ] O que fazer quando o envio para o Google Drive falhar.
