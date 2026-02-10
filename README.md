# Análise de Dados de E-commerce 

## 📋 Descrição do Projeto

Este projeto realiza uma análise completa de dados de um plataforma de e-commerce, investigando o comportamento de usuários, padrões de compra, eficiência de campanhas de marketing e métricas de valor vitalício (LTV) dos clientes.

## 🎯 Objetivo

Extrair insights estratégicos sobre:
- Crescimento de usuários e sessões
- Comportamento de retorno de clientes
- Tempo até primeira compra
- Eficiência de diferentes canais de aquisição
- Lifetime Value (LTV) por coorte de clientes
- Impacto do investimento em marketing

## 📊 Dados Utilizados

O projeto utiliza três conjuntos de dados principais:

### 1. **visits_log_us.csv** - Log de Visitantes
- `Uid`: Identificador único do usuário
- `Start Ts`: Timestamp de início da sessão
- `End Ts`: Timestamp de fim da sessão
- `Source Id`: Origem/fonte de tráfego do usuário

### 2. **orders_log_us.csv** - Log de Pedidos
- `Uid`: Identificador único do usuário
- `Buy Ts`: Timestamp da compra
- `Revenue`: Valor da compra

### 3. **costs_us.csv** - Custos de Marketing
- `dt`: Data do gasto
- `source_id`: Origem/fonte de tráfego
- `costs`: Valor investido em publicidade

## 📈 Análises Realizadas

### 1. **Crescimento de Usuários**
- Número de usuários únicos por dia, semana e mês
- Visualização de tendências temporais de adoção

### 2. **Atividade de Sessões**
- Número de sessões diárias
- Duração média das sessões ao longo do tempo
- Padrões de comportamento de usuários

### 3. **Frequência de Retorno**
- Análise do intervalo entre sessões
- Distribuição de tempo desde última visita
- Identificação de padrões de retenção

### 4. **Conversão de Clientes**
- Tempo até primeira compra após primeira visita
- Distribuição do período de conversão
- Taxa de conversão por período

### 5. **Análise de Coortes - Volume de Pedidos**
- Matriz de cohort mostrando número médio de pedidos por cliente
- Identificação de padrões de repetição de compras
- Comparação de comportamento entre coortes de aquisição

### 6. **Ticket Médio (AOV)**
- Valor médio das compras (overall)
- Evolução mensal do ticket médio
- Estabilidade de preços/vendas

### 7. **Lifetime Value (LTV)**
- LTV por usuário individual
- Análise de coortes acumulado ao longo do tempo
- Comparação de rentabilidade entre períodos

### 8. **Análise de Custos de Marketing**
- Total gasto em publicidade
- Distribuição de custos por fonte/canal
- Evolução temporal dos investimentos

### 9. **Customer Acquisition Cost (CAC)**
- CAC por fonte de tráfego
- Análise mensal de CAC por canal
- Eficiência de diferentes campanhas

## 🔍 Principais Conclusões

1. **Estabilidade de Sessões**: A duração média das sessões permanece estável (9-12 minutos) ao longo do período, indicando consistência no comportamento dos usuários.

2. **Crescimento com Sazonalidade**: Crescimento significativo no volume de sessões de meados de 2017 até novembro, com pico coincidindo com período de altos gastos em anúncios.

3. **Ineficiência da Fonte 3**: A fonte 3 apresenta o maior custo ao longo de todo o período, especialmente entre setembro e dezembro, mas com CAC consistentemente alto (12-18).

4. **Degradação de Coortes Recentes**: Coortes de 2017 apresentam LTV acumulado significativamente maior comparado com coortes recentes de 2018, indicando possível queda na qualidade do tráfego ou mudanças nas campanhas.

5. **Baixa Repetição de Compras**: A maioria dos clientes faz apenas uma compra. Após o primeiro mês, a média de pedidos por cliente cai drasticamente para 0.05-0.10.

6. **Ticket Médio Estável**: O faturamento médio mensal é consistente (4.0-5.5), com apenas duas quedas mais significativas em janeiro e junho.

7. **Oportunidade de Retenção**: O baixo volume de compras repetidas indica uma grande oportunidade para melhorias em estratégias de retenção e upsell.

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **Matplotlib**: Visualização de gráficos de linha e histogramas
- **Seaborn**: Criação de heatmaps e visualizações avançadas

## 📦 Dependências

```
pandas
matplotlib
seaborn
```

## 💻 Como Executar

1. Certifique-se de que Python 3.x está instalado
2. Instale as dependências:
   ```bash
   pip install pandas matplotlib seaborn
   ```
3. Coloque os arquivos CSV no diretório `/datasets/`:
   - `visits_log_us.csv`
   - `orders_log_us.csv`
   - `costs_us.csv`
4. Execute o notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```

## 📂 Estrutura do Projeto

```
Módulo 8/
├── README.md                    # Este arquivo
├── notebook.ipynb              # Análise completa do projeto
├── visits_log_us.csv           # Log de visitantes
├── orders_log_us.csv           # Log de pedidos
└── costs_us.csv                # Custos de marketing
```

## 🎓 Aprendizados-chave

- Manipulação de dados temporais com Pandas
- Agrupamento e agregação de dados
- Análise de coortes para avaliar ciclo de vida do cliente
- Visualização de dados multidimensionais
- Interpretação de métricas de e-commerce (LTV, CAC, AOV)
- Identificação de padrões em dados e geração de insights

## 📝 Notas Adicionais

Este projeto foi desenvolvido como parte do **Módulo 8** de um curso de Analista de Dados. Demonstra técnicas práticas de análise descritiva e exploratória de dados reais de uma plataforma de e-commerce.

---

**Última atualização**: Fevereiro de 2026
