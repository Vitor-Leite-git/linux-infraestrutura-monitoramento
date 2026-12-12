

# Arquitetura da Infraestrutura



## Visão geral



Este projeto utiliza duas máquinas virtuais com Oracle Linux 9, separando o servidor de monitoramento do servidor de banco de dados.



Essa arquitetura permite centralizar o monitoramento da infraestrutura e manter o banco de dados em um servidor independente.



## Componentes da infraestrutura



### 1. Servidor de Monitoramento



Responsável por coletar, armazenar e apresentar informações sobre o ambiente monitorado.



Principais tecnologias:

- Oracle Linux 9

- Zabbix Server 7.0

- Grafana 13

- Nginx

- PHP



### 2. Servidor de Banco de Dados



Responsável por hospedar o banco de dados utilizado pelo Zabbix.



Principais tecnologias:

- Oracle Linux 9

- MariaDB 10.5

- Zabbix Agent 2



---



## Diagrama da arquitetura




```mermaid
flowchart TB
    A[Administrador] -->|HTTPS| B[Nginx + Zabbix Web]
    B -->|Requisições| C[Zabbix Server]

    G[Grafana] -->|API HTTP/HTTPS| B

    C -->|Endereço IP do servidor de banco de dados| D[MariaDB]

    C -->|TCP 10050 - modo passivo| F[Zabbix Agent 2]
    F -->|TCP 10051 - modo ativo| C

    subgraph VM1["VM 1 - Servidor de Monitoramento"]
        B
        C
        G
    end

    subgraph VM2["VM 2 - Servidor de Banco de Dados"]
        F
        D
    end
```







