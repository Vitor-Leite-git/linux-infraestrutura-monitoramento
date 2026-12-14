# Instalação e configuração do MariaDB 10.5



## 1. Visão geral



Este documento apresenta a instalação e configuração do MariaDB 10.5 em uma máquina virtual com Oracle Linux 9, utilizada como servidor de banco de dados para o ambiente de monitoramento com Zabbix.



O servidor MariaDB opera em uma VM separada da VM responsável pelo Zabbix Server. A comunicação entre os servidores é realizada pela rede, com regras de firewall que restringem o acesso às origens necessárias.



Além do banco de dados, a máquina virtual executa o Zabbix Agent 2 para disponibilizar informações de monitoramento do próprio servidor.



## 2. Ambiente utilizado



| Componente | Versão / configuração |
|---|---|
| Sistema operacional | Oracle Linux 9 |
| Banco de dados | MariaDB 10.5.29 |
| Serviço | mariadb |
| Banco utilizado pelo Zabbix | zabbix |
| Agente de monitoramento | Zabbix Agent 2 7.0.32 |
| Porta do MariaDB | TCP 3306 |
| Porta do Agent 2 | TCP 10050 |



O ambiente utiliza duas máquinas virtuais:



- **Servidor de monitoramento:** executa o Zabbix Server 7.0 e o Grafana.

- **Servidor de banco de dados:** executa o MariaDB 10.5 e o Zabbix Agent 2.



## 3. Instalação do MariaDB



**Onde executar:** VM do MariaDB.



Instalação do servidor MariaDB utilizando os repositórios do Oracle Linux 9:



```bash

sudo dnf install mariadb-server -y

```



O pacote instalado disponibilizou a versão MariaDB 10.5.29.



## 4. Inicialização do serviço



**Onde executar:** VM do MariaDB.



Iniciar o serviço:



```bash

sudo systemctl start mariadb

```



Habilitar a inicialização automática durante a inicialização do sistema:



```bash

sudo systemctl enable mariadb

```



Verificar o estado do serviço:



```bash

sudo systemctl status mariadb

```



O serviço foi verificado como ativo e habilitado para inicialização automática.



## 5. Configuração do MariaDB



O arquivo de configuração principal utilizado pelo serviço é:



```text

/etc/my.cnf.d/mariadb-server.cnf

```



As configurações identificadas incluem:



```ini

[mysqld]

datadir=/var/lib/mysql

socket=/var/lib/mysql/mysql.sock

log-error=/var/log/mariadb/mariadb.log

pid-file=/run/mariadb/mariadb.pid

```



O MariaDB está escutando na porta TCP 3306 em todas as interfaces de rede, conforme verificação realizada com:



```bash

sudo ss -lntp | grep ':3306'

```



## 6. Banco de dados do Zabbix



O banco de dados utilizado pelo Zabbix é denominado `zabbix`.



A verificação confirmou a existência do banco e sua configuração de caracteres:



- Charset: `utf8mb4`

- Collation: `utf8mb4_bin`

- Quantidade de tabelas identificadas: 203



A conta utilizada pelo Zabbix possui permissões concedidas exclusivamente sobre o banco `zabbix`, sem privilégios globais sobre todos os bancos do servidor.



O acesso dessa conta também está restrito ao endereço IP da VM do Zabbix.



## 7. Comunicação entre os servidores



A comunicação entre o Zabbix Server, o MariaDB e o Zabbix Agent 2 utiliza regras específicas no firewall, limitando as origens autorizadas.



| Porta TCP | Servidor que recebe a conexão | Origem permitida | Finalidade 
|---|---|---|---
| 3306 | VM do MariaDB | VM do Zabbix | Comunicação com o banco de dados 
| 10050 | VM do MariaDB | VM do Zabbix | Consultas ao Agent 2 (modo passivo) 
| 10051 | VM do Zabbix | VM do MariaDB | Comunicação do Agent 2 (modo ativo) |



### 7.1. Regras de firewall



**Onde executar:** VM do MariaDB.



Permitir acesso ao MariaDB somente a partir da VM do Zabbix:



```bash

sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="IP_DA_VM_ZABBIX/32" port port="3306" protocol="tcp" accept'

```



Permitir consultas ao Agent 2 somente a partir da VM do Zabbix:



```bash

sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="IP_DA_VM_ZABBIX/32" port port="10050" protocol="tcp" accept'

```



**Onde executar:** VM do Zabbix.



Permitir conexões do Agent 2 da VM MariaDB ao Zabbix Server:



```bash

sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="IP_DA_VM_MARIADB/32" port port="10051" protocol="tcp" accept'

```



Após configurar as regras em cada máquina, aplicar as alterações no firewall da respectiva VM:



```bash

sudo firewall-cmd --reload

```



As regras utilizam `/32` para restringir o acesso ao endereço IP específico da máquina de origem.



## 8. Configuração do SELinux



O SELinux permanece no modo `Enforcing` na VM do MariaDB.



O controle de acesso é mantido ativo, sem desabilitar o mecanismo de segurança do sistema operacional.



A comunicação do processo Zabbix Server com o banco de dados também depende das permissões de segurança configuradas na VM do Zabbix. Portanto, eventuais ajustes de SELinux relacionados ao processo `zabbix_server` devem ser documentados na configuração daquela máquina, e não atribuídos à VM do MariaDB.



## 9. Instalação e configuração do Zabbix Agent 2



O Zabbix Agent 2 foi instalado na VM do MariaDB para disponibilizar métricas do próprio servidor ao ambiente de monitoramento.



**Onde executar:** VM do MariaDB.



Instalação:



```bash

sudo dnf install zabbix-agent2 -y

```



Inicialização e habilitação do serviço:



```bash

sudo systemctl start zabbix-agent2

sudo systemctl enable zabbix-agent2

```



Verificação do serviço:



```bash

sudo systemctl status zabbix-agent2

```



O agente utiliza o arquivo de configuração:



```text

/etc/zabbix/zabbix_agent2.conf

```



Foram identificadas as seguintes diretivas:



```ini

Server=IP_DA_VM_ZABBIX

ServerActive=IP_DA_VM_ZABBIX

```



- `Server`: define os servidores autorizados a realizar consultas passivas ao agente.

- `ServerActive`: define o servidor para o qual o agente solicita verificações ativas.



Dessa forma, o Agent 2 está configurado para trabalhar com os dois modos de verificação.



A porta TCP 10050 foi confirmada em estado de escuta na VM do MariaDB, enquanto a porta TCP 10051 foi liberada na VM do Zabbix para a comunicação do modo ativo.



## 10. Considerações finais



A VM do MariaDB foi configurada para atuar como servidor de banco de dados do ambiente de monitoramento.



A instalação contempla o MariaDB 10.5.29, o banco `zabbix`, as permissões de acesso restritas à VM do Zabbix, as regras específicas de firewall e o Zabbix Agent 2 para monitoramento local.



A separação entre o servidor de monitoramento e o servidor de banco de dados permite organizar os serviços em máquinas distintas, mantendo o controle de acesso à rede e os mecanismos de segurança do Oracle Linux 9.




