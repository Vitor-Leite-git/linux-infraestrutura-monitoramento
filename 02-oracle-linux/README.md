# Configuração do Oracle Linux 9

## Configuração e validação de rede

A configuração de rede das máquinas virtuais foi realizada para permitir a comunicação entre os servidores e garantir o funcionamento dos serviços de monitoramento.

Neste laboratório, as máquinas virtuais utilizam endereços IPv4 disponibilizados pelo DHCP, com reservas configuradas para manter os mesmos endereços IP.

As etapas a seguir apresentam a identificação dos servidores, a consulta dos parâmetros de rede e os testes de conectividade entre as máquinas.

### 1. Identificação dos servidores (Hostname)

O hostname é o nome utilizado pelo sistema operacional para identificar uma máquina dentro da infraestrutura.

No laboratório, cada máquina virtual possui um hostname próprio, facilitando sua identificação durante atividades de administração, configuração e monitoramento.

Os nomes utilizados são:

- **Servidor de monitoramento:** `tsrl-zabbix`.
- **Servidor de banco de dados:** `trsl-vitor-mariadb`.

Para consultar o hostname e outras informações do sistema operacional, utilizamos:

**Onde executar:** VM do Zabbix ou VM do MariaDB.

```bash
hostnamectl
```

O comando apresenta informações como o hostname configurado, a distribuição Linux, a versão do kernel e a arquitetura do sistema.

### 2. Identificação da interface de rede e do endereço IPv4

Após identificar os servidores, é importante verificar quais interfaces de rede estão disponíveis e quais endereços IP estão associados a elas.

Para consultar essas informações no Oracle Linux, utilizamos:

**Onde executar:** VM do Zabbix ou VM do MariaDB.

```bash
ip addr
```

Na saída do comando, podemos identificar:

- **Interface de rede:** nome da interface utilizada para a comunicação do sistema operacional com a rede.
- **Endereço IPv4:** endereço utilizado para identificar o servidor na rede.
- **Prefixo de rede:** indica o tamanho da rede, permitindo identificar a máscara de sub-rede correspondente.

Essa consulta permite verificar se cada máquina virtual está utilizando o endereço IPv4 esperado para a infraestrutura.

### 3. Identificação do gateway padrão

Depois de identificar o endereço IP e a interface de rede, podemos consultar a tabela de roteamento para verificar como o servidor encaminha o tráfego destinado a outras redes.

O gateway padrão é responsável por encaminhar esse tráfego quando o destino não pertence à rede local.

Para consultar a tabela de roteamento, utilizamos:

**Onde executar:** VM do Zabbix ou VM do MariaDB.

```bash
ip route
```

A saída permite identificar o gateway padrão, indicado pela rota iniciada por `default`, e a interface responsável pelo encaminhamento do tráfego.

### 4. Teste de conectividade ICMP

Com os parâmetros de rede identificados, podemos verificar se existe comunicação entre o servidor de monitoramento e o servidor de banco de dados.

Para isso, utilizamos o protocolo ICMP por meio do comando `ping`.

**Onde executar:** VM do Zabbix.

**Destino:** VM do MariaDB.

```bash
ping -c 4 IP_DO_SERVIDOR_MARIADB
```

O comando envia quatro pacotes ICMP ao endereço informado, permitindo verificar se existe comunicação de rede entre as máquinas virtuais.

O recebimento das respostas indica que o destino está respondendo às solicitações ICMP. A ausência de resposta, por outro lado, não significa necessariamente que todos os serviços de rede estejam indisponíveis.

### 5. Verificação de conectividade TCP

Além do teste ICMP, é importante verificar se a porta TCP utilizada pelo MariaDB está acessível a partir do servidor de monitoramento.

O MariaDB utiliza a porta TCP 3306 por padrão.

Para testar a conectividade com essa porta, utilizamos o Netcat:

**Onde executar:** VM do Zabbix.

**Destino:** VM do MariaDB, porta TCP 3306.

```bash
nc -zv IP_DO_SERVIDOR_MARIADB 3306
```

O comando verifica se é possível estabelecer uma conexão TCP com a porta especificada.

Uma conexão TCP bem-sucedida indica que a porta aceita conexões, mas não garante que a autenticação no banco de dados ou a execução de consultas SQL estejam funcionando.

Em caso de sucesso, o Netcat informa que a conexão com a porta foi estabelecida. Caso contrário, a mensagem retornada pode indicar bloqueio de comunicação, serviço indisponível ou ausência de conectividade.

Essa verificação complementa o teste ICMP e permite validar a comunicação com a porta utilizada pelo serviço de banco de dados.