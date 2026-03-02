# Desafio Técnico -- Engenharia de Dados

## 📌 Objetivo

Analisar os dados fornecidos e responder às questões propostas
utilizando SQL em ambiente de notebook (Google Colab), conforme
instruções do desafio.

------------------------------------------------------------------------

## 🛠️ Ambiente Utilizado

-   Python\
-   DuckDB (execução de SQL dentro do notebook)\
-   Pandas (manipulação inicial e tratamento de tipos)

------------------------------------------------------------------------

## Tratamento Inicial

-   Conversão das colunas de data (`created_at`, `paid_at`) para
    `datetime`.
-   Validação de consistência financeira:

``` sql
orders.total_value = SUM((order_items.qty * order_items.unit_price) - order_items.discount)
```

-   Padronização de tipos e validação de integridade básica.
-   Uso de `NULLIF` em divisões para evitar erro de divisão por zero.

------------------------------------------------------------------------

## Desafio 1 -- Faturamento Mensal

### Regras adotadas

-   Considerados apenas pedidos com status:
    -   `delivered`
    -   `completed`
-   Faturamento calculado com base em `orders.total_value`.
-   Período considerado: últimos 12 meses disponíveis na base (com base
    na data máxima presente nos dados).

### Métricas calculadas

-   Faturamento bruto\
-   Quantidade de pedidos\
-   Ticket médio

### Observação

O período foi definido dinamicamente com base na data máxima da base,
pois os dados não são atuais.

------------------------------------------------------------------------

## Desafio 2 -- Crescimento Trimestral por Seller

### Estratégia

-   Agregação de GMV por seller e trimestre.
-   Identificação do trimestre mais recente disponível na base.
-   Comparação entre trimestre atual e trimestre anterior.
-   Filtro aplicado: sellers com pelo menos 50 pedidos em ambos os
    trimestres.

### Fórmula de crescimento

``` sql
(gmv_atual / gmv_anterior - 1) * 100
```

### Observação

O último trimestre da base está incompleto (dados até novembro), o que
explica a queda generalizada observada entre os sellers.

------------------------------------------------------------------------

## Desafio 3 -- Descontos Abusivos

### Estratégia

1.  Cálculo do valor bruto por pedido:

``` sql
SUM(qty * unit_price)
```

2.  Cálculo do desconto total:

``` sql
SUM(discount)
```

3.  Cálculo do percentual de desconto sobre o valor bruto.
4.  Filtro de pedidos onde o desconto representa mais de 40%.
5.  Exclusão de pedidos cancelados.

### Resultado

Foram identificados **901** com desconto superior a 40%.

------------------------------------------------------------------------

## Desafio 4 -- Produto com Alto Volume e Nunca Mais Caro

### Critérios

-   Mais de 1000 unidades vendidas.
-   Nunca ter sido o item de maior valor unitário em nenhum pedido.

### Estratégia

-   Uso de `ROW_NUMBER()` para identificar o item mais caro dentro de
    cada pedido.
-   Identificação dos produtos que já foram "item mais caro".
-   Exclusão desses produtos da análise.
-   Filtro por volume total de unidades vendidas.

### Resultado

Nenhum produto atendeu simultaneamente aos critérios definidos.

### Validação adicional

-   Média de 2,68 itens por pedido.
-   800 produtos diferentes foram vendidos.
-   Todos os 800 produtos já apareceram ao menos uma vez como item de
    maior valor unitário.

### Conclusão

O cenário descrito no enunciado não ocorre na base fornecida.

------------------------------------------------------------------------

## Considerações Finais

-   As análises foram realizadas utilizando SQL estruturado dentro de
    notebook.
-   As decisões de modelagem foram baseadas em validação prévia da
    consistência dos dados.
-   Foram aplicadas boas práticas defensivas (como uso de `NULLIF`).
-   Todos os resultados foram validados para garantir
    coerência com o comportamento da base.

------------------------------------------------------------------------

## Como Executar

1.  Abrir o notebook no Google Colab.\
2.  Executar as células sequencialmente.\
3.  O ambiente instala automaticamente as dependências necessárias
    (`duckdb`).

------------------------------------------------------------------------

**Autor:**\
Murilo
