# 🧁 GestaoDoceriasConfeitarias

Sistema web de gestão para **docerias e confeitarias**, inspirado nas funcionalidades descritas em agenda de encomendas com limite diário, venda por peso (balança simulada),
ficha técnica com baixa automática de insumos, alerta de estoque mínimo, múltiplos canais de venda, impressão do pedido
com personalização, pagamentos e visão financeira.

## Tecnologias
Java 21 · Maven · Spring Boot 3.3 · Spring JDBC (`JdbcTemplate`, sem JPA) · PostgreSQL · Thymeleaf · Bootstrap 5 (CDN, responsivo) · **sem Lombok**.
Todo o código, banco e interface estão em português. Pacote base: `br.com.javaricci`.

## Como executar
1. Crie o banco e as tabelas (PostgreSQL 13+):
   ```bash
   psql -U postgres -f banco/01_criar_banco.sql
   psql -U postgres -d gestaodoceriasconfeitarias -f banco/02_criar_tabelas.sql
   ```
**Se utilizar o DUMP que está na pasta banco "gestaodoceriasconfeitarias.sql" não precisa executar os script acima, exceto a criação do database.**   
   
2. Ajuste usuário/senha em `src/main/resources/application.properties` (padrão: `postgres` / `postgres`).
3. Rode: `mvn spring-boot:run` e acesse <http://localhost:8080>.
(Requer JDK 21 e acesso à internet no navegador para carregar o Bootstrap via CDN.)

## Arquitetura (Clean / Hexagonal)
```
br.com.javaricci
├── dominio                 # núcleo: sem dependência de framework web
│   ├── modelo              # entidades (POJOs sem Lombok), PedidoConstrutor, records do painel
│   └── excecao             # NegocioExcecao
├── aplicacao               # casos de uso
│   ├── porta.saida         # interfaces dos repositórios (portas)
│   ├── servico             # regras de negócio (Estoque, Pedido, Pagamento, Compra, Produção...)
│   ├── comando             # objetos de entrada dos casos de uso
│   ├── pagamento           # Strategy + Factory de pagamento (estrategia/ = PIX, Débito, Crédito...)
│   └── evento              # Observer: baixa/estorno de estoque ao criar/cancelar pedido
├── infraestrutura.persistencia  # adaptadores JDBC (JdbcTemplate) das portas
└── apresentacao.controlador     # adaptadores web (Spring MVC + Thymeleaf)
```
Regra de dependência: `apresentacao → aplicacao → dominio` e `infraestrutura → aplicacao/dominio` (inversão de dependência via portas).

## Padrões de projeto utilizados
| Padrão | Onde |
|---|---|
| Repository / Ports & Adapters | `porta.saida.*Repositorio` + `*RepositorioJdbc` |
| Template Method | `RepositorioJdbcBase`, `ServicoCrudBase`, `EstrategiaCartaoBase` |
| Strategy | `EstrategiaPagamento` (Pix, Débito, Crédito, Dinheiro, Transferência, Vale-Refeição, Genérica) |
| Factory | `FabricaEstrategiaPagamento` |
| Builder | `PedidoConstrutor` |
| Observer | `PedidoCriadoEvento` / `PedidoCanceladoEvento` + `EstoquePedidoOuvinte` |
| State (máquina de estados) | `FluxoStatusPedido` |
| Command / DTO | `NovoPedidoComando`, `PagamentoComando` (records) |
| Dependency Injection / Singleton | Spring beans |

SOLID: responsabilidade única por camada/classe; abertura/fechamento (nova forma de pagamento = nova classe `@Component`);
Liskov nas estratégias; segregação via portas pequenas; inversão de dependência nas portas.
Cada repositório possui métodos **separados**: `inserir`, `atualizar`, `excluir`, `listar` (e `buscarPorId`).

## Banco de dados (ver `banco/02_criar_tabelas.sql`)
- **Domínio (substituem enums):** `categoria`, `unidade_medida`, `forma_pagamento`, `status_pedido`, `status_pagamento`, `tipo_movimentacao_estoque`, `tipo_entrega`, `canal_venda`, `parametro`.
- **Cadastros:** `cliente`, `fornecedor`, `insumo`, `produto`, `item_ficha_tecnica`.
- **Vendas:** `pedido`, `item_pedido`, `pagamento`.
- **Estoque/Compras/Produção:** `movimentacao_estoque`, `compra`, `item_compra`, `producao`.
- **Financeiro:** `conta_pagar`.

## Principais regras de negócio
- Estoque só muda via `EstoqueServico` e **toda variação gera uma movimentação** (auditoria). Estoque nunca fica negativo.
- Pedido criado → baixa o estoque dos produtos (evento). Cancelado → estorna estoque e pagamentos aprovados.
- Encomenda exige data futura e respeita `LIMITE_ENCOMENDAS_DIA` (tabela `parametro`).
- Entrega exige endereço. Pedido só vira *Entregue* se estiver totalmente pago.
- Produção baixa insumos pela ficha técnica e dá entrada no produto acabado. Compra dá entrada em insumos, atualiza o custo e pode gerar conta a pagar.
- Pagamento simulado: cartão terminado em `0000` é recusado; dinheiro calcula troco; crédito aceita 1–12 parcelas.
- Produtos "vendidos por peso" aceitam quantidade decimal (ex.: 0,350 kg) simulando a balança.

## Observação
O código foi escrito para Spring Boot 3.3 / Java 21; execute `mvn clean package` na primeira vez para validar o build no seu ambiente.
