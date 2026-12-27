# projeto-restaurando-fotos

Projeto particular que restaura fotos antigas, do tempo das câmeras de filme, para que as lembranças das famílias não se percam. A restauração é gratuita e o projeto vive de doações de qualquer valor.

> **Situação:** os fluxos abaixo descrevem como o produto deve funcionar. Eles foram desenhados e testados em um protótipo navegável, e ainda não foram implementados neste repositório.

## Fluxos

1. [Cadastro e login](#fluxo-1-cadastro-e-login)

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
