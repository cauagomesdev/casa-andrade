# 📋 Documentação — Casa Andrade
**Sistema de Gestão Interna — Loja de Ferramentas**

---

## 1. Visão Geral

Sistema web para uso interno da loja Casa Andrade. O objetivo é digitalizar e centralizar o controle de vendas, estoque, caixa e relatórios financeiros — substituindo controles manuais em papel ou planilhas.

**Não é um e-commerce.** O sistema é usado apenas pelos funcionários dentro da loja.

---

## 2. Usuários do Sistema

| Perfil | O que pode fazer |
|---|---|
| **Administrador** | Tudo — inclusive gerenciar funcionários e permissões |
| **Gerente** | Vendas, estoque (adicionar/remover itens), relatórios, pedidos |
| **Caixa** | Apenas registrar vendas e calcular troco |

---

## 3. Módulos do Sistema

### 3.1 🔐 Autenticação
- Login com usuário e senha
- Cada usuário tem um perfil (Admin, Gerente, Caixa)
- Telas e ações bloqueadas de acordo com o perfil

---

### 3.2 📦 Gestão de Estoque

**O que o sistema faz:**
- Cadastrar produto com: nome, categoria, preço de custo, preço de venda, quantidade atual, quantidade mínima (alerta de estoque baixo) e fornecedor
- Editar e desativar produtos
- Registrar entrada de produtos (quando chega mercadoria do fornecedor)
- Registrar saída manual (produto perdido, danificado, etc.)
- Exibir alerta quando a quantidade de um produto estiver igual ou abaixo da quantidade mínima cadastrada

**Regras de negócio:**
- Somente Gerente ou Administrador podem cadastrar, editar ou remover produtos
- O estoque é atualizado automaticamente a cada venda realizada
- O sistema não permite registrar uma venda com quantidade maior do que o estoque disponível

---

### 3.3 🛒 Vendas (PDV — Ponto de Venda)

**O que o sistema faz:**
- Buscar produto por nome ou código
- Adicionar produtos ao carrinho com quantidade
- Calcular o total da venda automaticamente
- Selecionar forma de pagamento: Dinheiro, Cartão de Débito, Cartão de Crédito, Pix
- Se pagamento em dinheiro: calcular e exibir o troco
- Finalizar venda e registrar no sistema

**Regras de negócio:**
- Qualquer usuário logado pode registrar uma venda
- Ao finalizar a venda, o estoque dos produtos vendidos é decrementado automaticamente
- Toda venda fica registrada com: data, hora, usuário que realizou, produtos, quantidades, valores e forma de pagamento

---

### 3.4 🛒 Pedidos ao Fornecedor

**O que o sistema faz:**
- Criar um pedido de reposição de estoque para um fornecedor
- Selecionar os produtos e quantidades desejadas
- Registrar o custo total do pedido
- Marcar pedido como "entregue" (o que dispara a entrada no estoque)

**Regras de negócio:**
- Somente Gerente ou Administrador podem criar pedidos
- O estoque só é atualizado quando o pedido for marcado como "entregue"
- O custo do pedido é registrado no fluxo de caixa como uma despesa

---

### 3.5 💰 Fluxo de Caixa

**O que o sistema faz:**
- Registrar entradas (vendas) e saídas (reposição de estoque, salários de funcionários, outras despesas)
- Exibir todas as movimentações do dia, separadas por tipo
- Exibir o saldo do dia (total de entradas − total de saídas)

**Regras de negócio:**
- Entradas de vendas são registradas automaticamente pelo módulo de vendas
- Entradas e saídas manuais (ex: pagamento de salário) só podem ser feitas por Gerente ou Administrador
- Cada movimentação tem: data, tipo (entrada/saída), categoria, valor e descrição

**Categorias de saída:**
- Reposição de estoque
- Salário de funcionário
- Conta/despesa operacional
- Outros

---

### 3.6 📊 Dashboard e Relatórios

**Painel principal (Dashboard):**
- Total de vendas do dia
- Total de vendas do mês
- Total de despesas do mês
- Lucro do mês (vendas − despesas)
- Produtos com estoque baixo (alerta)
- Últimas vendas realizadas

**Relatório de produtos:**
- Quais produtos mais vendem (ranking por quantidade vendida)
- Quais produtos menos vendem
- Quais produtos têm alta margem de lucro
- Produtos que sobram muito no estoque (compra-se mais do que vende)
- Produtos que acabam rápido no estoque (vende mais do que compra)

**Regras de negócio:**
- Dashboard é visível para todos os usuários logados
- Relatórios detalhados são visíveis apenas para Gerente e Administrador

---

## 4. Regras Gerais

- O sistema funciona apenas na rede local da loja (sem necessidade de acesso externo, inicialmente)
- Todo acesso requer login
- Toda ação importante é registrada com data, hora e usuário responsável
- O sistema deve funcionar em computador (desktop/notebook)

---

## 5. O que está FORA do escopo (por enquanto)

- Aplicativo mobile
- Acesso pela internet (fora da loja)
- Integração com maquininhas de cartão
- Emissão de nota fiscal
- Cadastro de clientes
