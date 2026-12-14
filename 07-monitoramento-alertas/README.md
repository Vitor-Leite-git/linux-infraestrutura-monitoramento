# Monitoramento e alertas

## 1. Visão geral

Este documento apresenta os recursos de monitoramento implementados no laboratório, utilizando o Zabbix Server 7.0 para coleta e gerenciamento de métricas e o Grafana 13.4.0 para visualização dos dados.

O monitoramento foi dividido em duas frentes:

- **Infraestrutura:** acompanhamento dos recursos dos servidores monitorados.

- **Banco de dados:** acompanhamento específico do MariaDB, incluindo disponibilidade, conexões e desempenho.

## 2. Integração entre Zabbix e Grafana

O Grafana foi integrado ao Zabbix por meio do plugin `alexanderzobnin-zabbix-app`, versão 6.12.0.

A conexão utiliza a API do Zabbix, permitindo consultar as métricas coletadas e apresentá-las nos painéis do Grafana.

A integração foi validada pela opção **Save & Test**, que confirmou a comunicação com a API do Zabbix, versão 7.0.32.

## 3. Dashboards implementados

Foram criados dashboards no Grafana para visualizar as principais métricas dos servidores monitorados.

### 3.1 CPU

Apresenta informações sobre a utilização do processador.

### 3.2 Memória RAM

Permite acompanhar o consumo de memória RAM.

### 3.3 Armazenamento

Apresenta o percentual de espaço utilizado no sistema de arquivos raiz (`/`).

Item utilizado:

- `FS [/]: Space: Used, in %`

### 3.4 Rede

Apresenta o tráfego de entrada e saída da interface de rede `enX1`.

Itens utilizados:

- `Interface enX1: Bits received`

- `Interface enX1: Bits sent`

## 4. Configuração de disparadores no Zabbix

Todos os disparadores descritos a seguir foram configurados no Zabbix. Eles permitem identificar situações anormais na infraestrutura e no banco de dados MariaDB.

### 4.1 Disparadores de monitoramento da infraestrutura

Foram configurados disparadores para identificar situações anormais nos recursos da infraestrutura.

| Monitoramento | Condição configurada |
|---|---|
| CPU | Utilização acima de 80% |
| Memória RAM | Utilização acima de 90% |
| Disco | Espaço utilizado acima de 80% |
| Disponibilidade | Host indisponível |
| Rede | Interface de rede indisponível |

### 4.2 Disparadores de monitoramento do MariaDB

O monitoramento específico do banco de dados utiliza o template `MySQL by Zabbix agent 2`.

Foram avaliados e mantidos 11 disparadores, com foco na disponibilidade, conexões e desempenho do MariaDB.

#### 4.2.1 Ajustes realizados

| Disparador | Janela de avaliação |
|---|---:|
| Service is down | 2 minutos |
| Refused connections | 2 minutos |
| Failed to fetch info data | 5 minutos |

#### 4.2.2 Disparadores mantidos

Os demais disparadores foram mantidos com as configurações originais do template:

- Server has aborted connections: 5 minutos.

- Server has slow queries: 5 minutos.

- On-disk temporary tables: 5 minutos.

- Internal temporary tables: 5 minutos.

- Temporary files: 5 minutos.

- Buffer pool utilization: 5 minutos.

- Service has been restarted: 10 minutos.

- Version has changed: comparação entre as últimas versões coletadas.

### 4.3 Níveis de severidade

Os disparadores utilizam os seguintes níveis de severidade do Zabbix:

| Severidade | Significado |
|---|---|
| Warning | Aviso |
| Average | Médio |
| High | Alto |
| Information | Informativo |

## 5. Registro de ocorrências

A captura abaixo apresenta ocorrências identificadas pelo Zabbix Web, demonstrando o monitoramento da infraestrutura e do banco de dados MariaDB.

![Captura de ocorrência](../screenshots/Captura%20de%20ocorr%C3%AAncia.png)

