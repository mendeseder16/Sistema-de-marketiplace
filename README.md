# Sistema-de-marketiplace

 esquema conceitual utilizando a sintaxe Mermaid (focada em entidades, atributos e chaves):
mermaid
erDiagram
    VENDEDOR ||--o{ PRODUTO : "cadastra"
    CATEGORIA ||--o{ PRODUTO : "classifica"
    PRODUTO ||--o{ ITEM_PEDIDO : "esta_em"
    PEDIDO ||--|{ ITEM_PEDIDO : "contem"
    CLIENTE ||--o{ PEDIDO : "realiza"
    PEDIDO ||--|| ENTREGA : "gera"

    VENDEDOR {
        int id_vendedor PK
        string razao_social
        string cnpj
        string localizacao
    }

    PRODUTO {
        int id_produto PK
        int id_vendedor FK
        int id_categoria FK
        string nome
        float preco
    }

    CATEGORIA {
        int id_categoria PK
        string nome_categoria
    }

    ITEM_PEDIDO {
        int id_pedido FK
        int id_produto FK
        int quantidade
        float valor_unitario
    }

    PEDIDO {
        int id_pedido PK
        int id_cliente FK
        datetime data_pedido
        float total
        string status_pedido
    }

    CLIENTE {
        int id_cliente PK
        string nome_completo
        string cpf
        string email
    }

    ENTREGA {
        int id_entrega PK
        int id_pedido FK
        string codigo_rastreio
        string status_entrega
        datetime data_estimada
    }
Use o código com cuidado.

O que mudou neste esquema:
Vendedor (Seller): Agora os produtos não "nascem" na loja, eles pertencem a alguém, permitindo um modelo de marketplace.

Item_Pedido (N:N): Note que a PK aqui costuma ser uma chave composta (id_pedido + id_produto), essencial para identificar qual produto pertence a qual carrinho.

Logística (Entrega): Foi adicionada uma entidade separada para o rastreio, permitindo que o status do pagamento seja independente do status da entrega física
