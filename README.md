# projeto-restaurando-fotos

Projeto particular que restaura fotos antigas, do tempo das câmeras de filme, para que as lembranças das famílias não se percam. A restauração é gratuita e o projeto vive de doações de qualquer valor.

> **Situação:** os fluxos abaixo descrevem como o produto deve funcionar. Eles ainda não foram implementados neste repositório. O protótipo navegável cobre a versão 1, e as mudanças da versão 2 ainda não chegaram às telas.

## O que há de novo nesta versão

**Versão 2 dos fluxos, 27/12/2026**

Novos fluxos:

- [Pedido montado na rua](#fluxo-4-pedido-montado-na-rua): o responsável monta o pedido durante a visita, e ele aparece na conta da pessoa depois do cadastro.
- [Exclusão da conta](#fluxo-5-exclusão-da-conta): a pessoa apaga a conta e as fotos por conta própria.

Mudanças nos fluxos que já existiam:

| Assunto | Antes | Agora |
|---|---|---|
| Entrada na conta | Em aberto: senha ou código por e-mail | E-mail e senha |
| E-mail | Não era confirmado | Confirmado por link antes de a conta abrir |
| WhatsApp | Só para quem escolhia receber por ele | Obrigatório para todos |
| Fotos por pedido | Sem limite | Até 6 |
| Pedidos por pessoa | Sem limite | Um pedido em aberto por vez |
| Falha no Google Drive | Em aberto | 3 tentativas e, depois, aviso só ao responsável |
| Doações de conta excluída | Não previsto | O valor continua no total, sem o nome |

O fluxo de doação não mudou.

## Fluxos

1. [Cadastro e login](#fluxo-1-cadastro-e-login)
2. [Do envio à entrega das fotos](#fluxo-2-do-envio-à-entrega-das-fotos)
3. [Doação](#fluxo-3-doação)
4. [Pedido montado na rua](#fluxo-4-pedido-montado-na-rua)
5. [Exclusão da conta](#fluxo-5-exclusão-da-conta)

O que ainda falta definir está em [Decisões em aberto](#decisões-em-aberto).

### Quem participa

| Participante | Papel |
|---|---|
| **Pessoa** | Cria a conta, envia as fotos, acompanha a fila e doa, se quiser. Pode ser um familiar mais jovem cuidando das fotos de um idoso |
| **Site** | Registra contas, pedidos e doações, e calcula a vez na fila |
| **Google Drive** | Guarda as fotos de cada pedido em uma pasta própria |
| **Responsável** | Restaura as fotos, devolve o resultado, confere as doações e monta pedidos nas visitas |

### Fluxo 1: cadastro e login

Para enviar fotos é preciso ter conta. Para doar, não.

```mermaid
flowchart TD
    A["Pessoa toca em Enviar fotos ou em Entrar"] --> B{"Já tem conta?"}
    B -- Não --> C["Informa nome completo, e-mail, WhatsApp e senha"]
    C --> D["Escolhe receber as fotos por WhatsApp ou e-mail"]
    D --> L["Site manda o link de confirmação no e-mail"]
    L --> M["Pessoa abre o e-mail e toca no link"]
    M --> F["Site confere os dados e abre a conta"]
    B -- Sim --> E["Digita e-mail e senha"]
    E --> F
    F --> P["Site liga à conta o pedido montado na rua, se houver"]
    P --> G["Minha conta mostra pedido, situação, vez na fila e doações"]
```

**Dados do cadastro**

| Campo | Obrigatório | Regra |
|---|---|---|
| Nome completo | Sim | Pelo menos nome e sobrenome |
| E-mail | Sim | Uma conta por e-mail, confirmado por link |
| WhatsApp com DDD | Sim | Usado para devolver as fotos e para reconhecer o pedido montado na rua |
| Senha | Sim | Mínimo de 8 letras ou números |
| Como receber as fotos | Sim | WhatsApp ou e-mail |
| Aceite do uso dos dados | Sim | Dados usados só para restaurar e devolver as fotos |

**Regras**

- A conta nova só abre depois que o e-mail é confirmado. Assim, as fotos não vão para a pessoa errada.
- Quem tocou em "Enviar fotos" segue para o envio depois de entrar na conta.
- A pessoa pode trocar entre WhatsApp e e-mail quando quiser. A troca vale também para o pedido ainda não entregue.
- A tela de entrada é a mesma para todos. A conta do responsável abre o painel, e as demais abrem Minha conta.

### Fluxo 2: do envio à entrega das fotos

```mermaid
sequenceDiagram
    actor P as Pessoa
    participant S as Site
    participant D as Google Drive
    actor R as Responsável
    P->>S: Toca em Enviar fotos
    alt Já tem pedido em aberto
        S-->>P: Mostra o pedido atual e pede para esperar a entrega
    else Não tem pedido em aberto
        P->>S: Anexa até 6 fotos e um recado opcional
        P->>S: Autoriza o uso e confirma o envio
        S->>S: Cria 1 pedido com ID e data e guarda uma cópia das fotos
        S->>S: Calcula a vez na fila
        S-->>P: Mostra o ID e a vez, também em Minha conta
        S->>D: Envia as fotos para a pasta do pedido, em até 3 tentativas
        opt As 3 tentativas falharam
            S-->>R: Avisa que o envio ao Drive falhou
            R->>D: Guarda as fotos manualmente
        end
        S-->>R: Mostra o pedido no painel
        R->>S: Marca como Restaurando
        R->>D: Abre a pasta e restaura as fotos
        R->>P: Devolve as fotos por WhatsApp ou e-mail
        R->>S: Marca como Entregue
        S->>S: A fila anda uma posição
        S-->>P: Libera o download e um novo envio
    end
```

**Regras**

- Cada pedido tem **até 6 fotos**, e cada pessoa tem **só um pedido em aberto**. Ela pode enviar outro quando o atual for entregue ou cancelado.
- O pedido montado na rua também conta como pedido em aberto.
- O ID é sequencial, com 4 dígitos. A pasta no Drive usa ID e data de envio: `0013_2026-12-27`.
- A fila segue a **ordem de chegada**. A vez é a quantidade de pedidos em aberto na frente, mais um. Pedidos em aberto são os que estão "Na fila" ou "Restaurando".
- O site guarda uma cópia das fotos até que elas estejam no Drive. Sem essa cópia, o responsável não teria o que guardar manualmente.
- Quando as 3 tentativas falham, a pessoa não é avisada, porque o pedido dela continua valendo normalmente.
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

### Fluxo 4: pedido montado na rua

Durante as visitas, o responsável usa a conta de administrador para montar o pedido no lugar da pessoa.

```mermaid
flowchart TD
    A["Responsável visita a casa e explica o projeto"] --> B["Pede autorização e anota nome, e-mail e WhatsApp"]
    B --> C{"A pessoa já tem pedido em aberto?"}
    C -- Sim --> D["Site avisa que é preciso esperar a entrega"]
    C -- Não --> E["Responsável registra até 6 fotos e monta o pedido"]
    E --> F["Site cria o pedido com ID e coloca na fila"]
    F --> G["Pessoa ou familiar cria a conta e confirma o e-mail"]
    G --> H{"E-mail e WhatsApp são iguais aos do pedido?"}
    H -- Os dois --> I["Site liga o pedido à conta"]
    I --> J["Pessoa vê o pedido e a situação em Minha conta"]
    H -- Só um --> K["Site pergunta se houve engano no contato"]
    K -- Corrige --> G
    K -- Está tudo certo --> L["Pessoa fala com o responsável"]
    H -- Nenhum --> M["A conta abre normalmente, sem pedido"]
```

**Regras**

- O pedido entra na fila na hora, mesmo que a pessoa ainda não tenha conta.
- O pedido só é ligado à conta quando **o e-mail e o WhatsApp são iguais** aos anotados na visita.
- Se só um dos dois for igual, nada é ligado, e a pessoa é perguntada se houve engano. O aviso não mostra fotos, nome nem o contato anotado, para não expor os dados de outra pessoa.
- A autorização dada na visita fica registrada no pedido.

### Fluxo 5: exclusão da conta

```mermaid
flowchart TD
    A["Pessoa toca em Excluir minha conta"] --> B["Site avisa que tudo ligado à conta será apagado"]
    B --> C{"Confirma a exclusão?"}
    C -- Não --> D["Volta para Minha conta e nada muda"]
    C -- Sim --> E["Site tira da fila o pedido em aberto"]
    E --> F["Apaga as pastas com as fotos no Google Drive"]
    F --> G["Apaga pedidos, recados e dados pessoais"]
    G --> H["Mantém o valor das doações, sem o nome"]
    H --> I["Pessoa recebe por e-mail a confirmação da exclusão"]
```

**Regras**

- A exclusão é definitiva.
- O valor das doações continua no total do projeto, sem nada que identifique quem doou. Assim, o total continua igual ao do extrato.

### Decisões em aberto

- [ ] O que o responsável faz quando só um contato é igual e a pessoa diz que não houve engano.
