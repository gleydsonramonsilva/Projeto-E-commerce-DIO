# 🛒 Modelagem Conceitual e Lógica de Banco de Dados — E-commerce

Este repositório apresenta o projeto de modelagem de banco de dados relacional (EER) para um cenário de **E-commerce**, contemplando o refinamento das regras de negócio para clientes Pessoa Física (PF) e Pessoa Jurídica (PJ), múltiplas formas de pagamento e rastreamento de entregas.

---

## 📐 Diagrama Entidade-Relacionamento Estendido (EER)

![Diagrama EER E-commerce](./diagrama_ecommerce.png)

---

## 🎯 Requisitos e Refinamentos Aplicados

Além da estrutura base de produtos, estoques, fornecedores, vendedores terceiros e pedidos, o modelo foi refinado para atender às seguintes regras de negócio:

### 1. Especialização Exclusiva de Clientes (`Cliente`, `Cliente_PF`, `Cliente_PJ`)
* **Regra:** Uma conta pode ser Pessoa Física (PF) ou Pessoa Jurídica (PJ), mas nunca possuir ambas as informações simultaneamente (`XOR`).
* **Implementação:** Criação da entidade base `Cliente` com um campo discriminador `TipoCliente ENUM('PF', 'PJ')` e relacionamentos `1:1` opcionais (`0..1`) com `Cliente_PF` (CPF único) e `Cliente_PJ` (CNPJ único). A restrição de exclusividade é reforçada no banco de dados por meio de *triggers* (`BEFORE INSERT`).

### 2. Múltiplas Formas de Pagamento (`FormaPagamento` e `Pedido_Pagamento`)
* **Regra:** Um cliente pode cadastrar mais de uma forma de pagamento e utilizar uma ou mais delas para quitar um pedido.
* **Implementação:** Relacionamento `1:N` entre `Cliente` e `FormaPagamento` (cartão de crédito, débito, Pix, boleto) e tabela associativa `Pedido_Pagamento` (`N:M`) vinculando pedidos às formas de pagamento utilizadas, registrando o `ValorPago` em cada modalidade.

### 3. Rastreamento de Entregas (`Entrega`)
* **Regra:** Toda entrega deve possuir status atualizado e código de rastreio.
* **Implementação:** Entidade `Entrega` vinculada a `Pedido` (`1:N`), contendo `StatusEntrega` (*Preparando envio, Postado, Em trânsito, Saiu para entrega, Entregue, Devolvido*), `CodigoRastreio` único, `Transportadora` e `DataAtualizacao`.

---

## 🗂️ Estrutura das Tabelas

| Tabela | Descrição |
| :--- | :--- |
| **`Cliente`** | Dados comuns de contato, endereço e tipo de conta (`PF` ou `PJ`). |
| **`Cliente_PF`** | Dados específicos de Pessoa Física (`Nome`, `CPF`, `DataNascimento`). |
| **`Cliente_PJ`** | Dados específicos de Pessoa Jurídica (`RazaoSocial`, `NomeFantasia`, `CNPJ`). |
| **`FormaPagamento`** | Meios de pagamento cadastrados por cada cliente. |
| **`Pedido`** | Registro das compras realizadas, status geral e valor do frete. |
| **`Pedido_Pagamento`** | Associação entre pedidos e formas de pagamento com valor pago. |
| **`Entrega`** | Acompanhamento logístico com status e código de rastreamento. |
| **`Produto`** | Catálogo de produtos disponíveis com categoria, descrição e valor. |
| **`Relacao_Produto_Pedido`** | Itens e quantidades vinculados a cada pedido. |
| **`Estoque`** / **`Produto_has_Estoque`** | Centros de distribuição e saldo disponível por produto. |
| **`Fornecedor`** / **`Disponibilizando_Produto`** | Cadastro de fornecedores e produtos fornecidos. |
| **`Terceiro_Vendedor`** / **`Produtos_por_Vendedor`** | Parceiros de marketplace e estoque ofertado por cada vendedor. |

---

## 🛠️ Tecnologias Utilizadas

* **MySQL Workbench** (Modelagem EER e Engenharia Avante)
* **MySQL / SQL** (DDL, Constraints e Triggers)
