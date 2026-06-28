# Case NYC Taxi — Mentoria Julia Coelho

Modelagem dimensional dos dados públicos de viagens do **Yellow Taxi** de Nova York (NYC TLC), com o objetivo de transformar o dado bruto em uma estrutura que viabilize análises de negócio.

## Objetivo

Tornar o modelo de dados apto a responder três frentes de análise:

- **Padrões de Demanda** — volume de corridas, sazonalidade e distribuição por horário.
- **Otimização de Rotas** — relação entre distância, duração e tarifas das corridas.
- **Comportamento do Usuário** — forma de pagamento, número de passageiros e perfil de gorjetas.

As dimensões adicionadas ao modelo de origem trazem descrições legíveis para códigos que, originalmente, existiam apenas como identificadores numéricos — viabilizando essas análises.

## Estrutura do repositório

```
.
├── archives/   # Dados brutos (.parquet) do Yellow Taxi, um arquivo por mês
├── doc/        # Dicionário de dados oficial (NYC TLC)
├── scripts/    # Notebook PySpark com o pipeline de tratamento
├── image.png       # Diagrama do modelo de origem (RAW)
├── image-1.png      # Diagrama do modelo final (dimensional)
└── read-me.md
```

## Fonte dos dados

Os arquivos em [`archives/`](archives/) são os dados públicos de viagens do Yellow Taxi disponibilizados pela NYC Taxi & Limousine Commission, em formato Parquet (um arquivo por mês). O dicionário de dados oficial está em [`doc/data_dictionary_trip_records_yellow.pdf`](doc/data_dictionary_trip_records_yellow.pdf).

## Modelo de origem (RAW)

A tabela `financial_transactions_origin` representa o dado bruto, como recebido da fonte, sem nenhum tratamento:

![Modelo de origem com as colunas originais do Yellow Taxi](image.png)

## Pipeline de tratamento

O notebook [`scripts/Yellow Taxi.ipynb`](<scripts/Yellow Taxi.ipynb>) processa os dados em PySpark (Databricks):

1. **Leitura** dos arquivos Parquet de origem.
2. **Seleção das colunas relevantes**: `VendorID`, `RatecodeID`, `payment_type`, `tpep_pickup_datetime`, `tpep_dropoff_datetime`, `passenger_count`, `total_amount`.
3. **Tratamento**: remoção de duplicatas e conversão dos campos de data/hora para `timestamp`.
4. **Criação das dimensões** (lookups estáticos, conforme o dicionário de dados oficial):
   - `RateCode` — tipo de tarifa final da corrida (Standard, JFK, Newark, Negotiated fare, etc.).
   - `Vendor/Provider` — fornecedor do serviço de táxi.
   - `Payment` — forma de pagamento (cartão, dinheiro, sem cobrança, etc.).
5. **Join das dimensões** com a tabela de fatos, substituindo os códigos numéricos por suas descrições para consulta direta.

## Modelo final (dimensional)

Resultado: um modelo estrela com a tabela de fatos `financial_transactions` central e três dimensões descritivas:

![Modelo final com as dimensões de fornecedor, tarifa e forma de pagamento](image-1.png)

| Dimensão | Chave | Descreve |
|---|---|---|
| `provider_tpep` | `vendor_id` | Fornecedor do serviço de táxi |
| `final_rate_code` | `ratecode_id` | Tipo de tarifa aplicada na corrida |
| `pay_type` | `payment_id` | Forma de pagamento utilizada |

## Tecnologias

- **PySpark** / **Databricks** para o processamento dos dados.
- **Parquet** como formato de armazenamento dos dados brutos.
