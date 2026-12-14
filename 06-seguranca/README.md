# Segurança do ambiente



## 1. Visão geral



Este documento apresenta os mecanismos de segurança configurados nas máquinas virtuais do laboratório de monitoramento, baseado no Oracle Linux 9.



O objetivo é documentar os controles utilizados para restringir o acesso aos serviços, proteger a comunicação entre as máquinas virtuais e permitir o funcionamento dos componentes do ambiente.



As configurações estão organizadas em três áreas:



- **Firewall (firewalld):** controle de tráfego de rede, com regras de acesso às portas dos serviços e restrições por endereço de origem.

- **SELinux:** controle de acesso obrigatório, com políticas necessárias para permitir as comunicações entre os serviços.

- **HTTPS e certificados:** configuração de conexões criptografadas para acesso às interfaces web.

## 2. Configuração do firewall



O firewall `firewalld` foi utilizado para controlar o tráfego de rede entre as máquinas virtuais e o computador cliente.



As regras foram configuradas para permitir somente o acesso necessário aos serviços do laboratório, restringindo as origens quando aplicável.



### 2.1. Portas utilizadas



| Porta TCP | Serviço | Finalidade |

|---|---|---|

| 3000 | Grafana | Acesso à interface web do Grafana |

| 3306 | MariaDB | Comunicação do Zabbix Server com o banco de dados |

| 8080 | Zabbix | Acesso HTTPS à interface web e à API |

| 10050 | Zabbix Agent 2 | Verificações passivas pelo Zabbix Server |

| 10051 | Zabbix Server | Recebimento de conexões de verificações ativas |



Os endereços IP utilizados nas regras serão representados por identificadores, evitando a exposição de informações da rede local.

### 2.2. Regras por máquina virtual



**VM do Zabbix**



- TCP 8080: acesso HTTPS à interface web e à API, permitido a partir do computador Windows e da VM Grafana.

- TCP 10051: recebimento de conexões do Zabbix Agent 2 da VM MariaDB.



**VM do MariaDB**



- TCP 3306: acesso ao banco de dados permitido somente a partir da VM do Zabbix.

- TCP 10050: acesso ao Zabbix Agent 2 permitido somente a partir da VM do Zabbix.



**VM do Grafana**



- TCP 3000: acesso à interface web permitido somente a partir do computador Windows.



As regras utilizam restrições por endereço IP de origem, reduzindo a exposição dos serviços na rede do laboratório.

## 3. Configuração do SELinux

O SELinux foi mantido em funcionamento no ambiente, com ajustes específicos para permitir a comunicação entre os serviços.



### 3.1. Comunicação do Zabbix Server com o MariaDB



Durante a configuração do ambiente, o SELinux impediu que o processo do Zabbix Server estabelecesse conexão com o banco de dados MariaDB pela porta TCP 3306.



Para permitir a comunicação, foram aplicados os seguintes ajustes:



- Ativação do booleano `zabbix_can_network`, permitindo que o domínio `zabbix_t` realize conexões de rede.

- Aplicação do módulo de política local `zabbix_mariadb`, versão 1.0, permitindo a conexão do domínio `zabbix_t` com portas identificadas pelo tipo `mysqld_port_t`.



Esses ajustes permitiram a comunicação entre o Zabbix Server e o banco de dados sem desativar o SELinux.



### 3.2. Manutenção do SELinux



O SELinux permaneceu habilitado durante a configuração do laboratório. Os ajustes foram direcionados às permissões necessárias para o funcionamento dos serviços, preservando o mecanismo de controle de acesso.

## 4. HTTPS e certificados



As interfaces web do Zabbix e do Grafana foram configuradas para utilizar HTTPS, com certificados autoassinados gerados localmente.



### 4.1. Zabbix



O acesso à interface web e à API do Zabbix foi configurado com HTTPS por meio do Nginx.



- Nome utilizado: `zabbix.aguiar.com.br`

- Porta TCP: `8080`

- Certificado: autoassinado.

- Configuração realizada no servidor Nginx.



### 4.2. Grafana



O Grafana foi configurado para utilizar HTTPS diretamente pelo próprio serviço, sem utilizar o Nginx como proxy.



- Nome utilizado: `grafana.aguiar.com.br`

- Porta TCP: `3000`

- Certificado: autoassinado.

- Configuração realizada em `/etc/grafana/grafana.ini`.



### 4.3. Considerações sobre certificados autoassinados



Como os certificados foram gerados localmente e não emitidos por uma autoridade certificadora reconhecida pelo navegador, pode ser exibido um aviso de segurança durante o acesso.



O uso de HTTPS permite criptografar a comunicação entre o navegador e as interfaces web, mesmo em um ambiente de laboratório com certificados autoassinados.
