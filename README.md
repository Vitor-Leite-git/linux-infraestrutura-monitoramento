\# Linux Infrastructure Monitoring \& Security Lab



\## Sobre o projeto



Este projeto apresenta a implementação de um laboratório de infraestrutura Linux voltado para monitoramento, administração de sistemas, integração de serviços e segurança da informação.



O ambiente foi desenvolvido utilizando máquinas virtuais independentes, com o objetivo de simular atividades encontradas em ambientes corporativos de infraestrutura de TI.



O laboratório contempla a instalação, configuração, integração, monitoramento e aplicação de controles de segurança em diferentes serviços.



\## Arquitetura da infraestrutura



O ambiente é composto por duas máquinas virtuais:



\- \*\*Servidor de monitoramento:\*\* Oracle Linux 9, Zabbix Server 7.0, Grafana 13.3, Nginx e PHP.

\- \*\*Servidor de banco de dados:\*\* Oracle Linux 9 e MariaDB 10.5.



A comunicação entre os componentes permite que o Zabbix consulte o banco de dados MariaDB e que o Grafana apresente os dados coletados pelo Zabbix.



\## Tecnologias utilizadas



| Tecnologia | Aplicação |

|---|---|

| Oracle Linux 9 | Sistema operacional |

| Zabbix 7.0 | Monitoramento de infraestrutura |

| Grafana 13.3 | Visualização de métricas |

| MariaDB 10.5 | Banco de dados |

| Nginx | Servidor web |

| PHP 8.0 | Suporte à interface web do Zabbix |

| SELinux | Controle de acesso obrigatório |

| Firewall | Controle de comunicação entre serviços |

| HTTPS | Comunicação criptografada |



\## Implementações realizadas



\- Instalação e configuração do Zabbix Server.

\- Instalação e configuração do MariaDB em servidor independente.

\- Integração entre Zabbix e MariaDB.

\- Instalação e configuração do Grafana.

\- Integração do Grafana com o Zabbix por meio de API.

\- Configuração de acesso HTTPS ao Zabbix.

\- Configuração de regras específicas de firewall.

\- Análise e correção de bloqueios do SELinux.

\- Configuração do Zabbix Agent 2.

\- Criação de dashboards de monitoramento.

\- Configuração e testes de alertas.



\## Monitoramento implementado



O ambiente contempla o monitoramento de:



\- CPU.

\- Memória RAM.

\- Armazenamento.

\- Tráfego de rede.

\- Estado de serviços Linux.



\## Segurança da infraestrutura



Foram aplicadas configurações voltadas à proteção dos serviços e à comunicação entre servidores, incluindo:



\- Regras específicas de firewall.

\- Análise de eventos AVC do SELinux.

\- Criação de política SELinux específica para comunicação necessária entre serviços.

\- Configuração de HTTPS.

\- Controle de permissões de acesso.



\## Troubleshooting



Durante a implementação foram investigados e solucionados problemas relacionados a:



\- Comunicação entre Zabbix e MariaDB.

\- Permissões e bloqueios do SELinux.

\- Comunicação entre Grafana e API do Zabbix.

\- Configuração de certificados HTTPS.

\- Monitoramento de serviços Linux.



\## Objetivo profissional



Este laboratório foi desenvolvido com o propósito de aprofundar conhecimentos práticos em administração Linux, monitoramento de infraestrutura, redes, segurança de sistemas e resolução de problemas técnicos.



O projeto também serve como documentação técnica e portfólio de aprendizado prático.



\---



\*\*Autor:\*\* Vitor Leite Aguiar

