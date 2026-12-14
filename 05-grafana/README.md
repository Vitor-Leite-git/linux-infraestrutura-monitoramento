# Instalação e configuração do Grafana 13.4.0

## 1. Visão geral

Este documento apresenta o processo de instalação e configuração do Grafana 13.4.0 em uma máquina virtual com Oracle Linux 9, integrado ao ambiente de monitoramento Zabbix 7.0.

O Grafana permite consultar métricas coletadas pelo Zabbix e apresentá-las em dashboards, facilitando a visualização e análise dos recursos monitorados.

### Arquitetura do ambiente

O laboratório utiliza três máquinas virtuais separadas:

| Máquina virtual | Serviços |
|---|---|
| Servidor Zabbix | Zabbix Server, Nginx e PHP |
| Servidor MariaDB | MariaDB 10.5 e Zabbix Agent 2 |
| Servidor Grafana | Grafana 13.4.0 |

A comunicação entre Grafana e Zabbix ocorre por meio da API do Zabbix, utilizando HTTPS.

## 2. Instalação do Grafana

**Onde executar:** VM do Grafana.

A instalação foi realizada utilizando o pacote RPM disponibilizado pela documentação oficial do Grafana.

```bash
sudo yum install -y https://dl.grafana.com/grafana/release/13.4.0/13.4.0_47910217634_linux_amd64.rpm
```

### 2.1. Verificação da versão instalada

**Onde executar:** VM do Grafana.

```bash
grafana-server -v
```

Versão instalada: **13.4.0**.

### 2.2. Inicialização e habilitação do serviço

O serviço do Grafana foi habilitado para iniciar automaticamente com o sistema.

**Onde executar:** VM do Grafana.

```bash
sudo systemctl enable --now grafana-server
```

Para verificar o estado do serviço:

```bash
sudo systemctl status grafana-server
```

## 3. Configuração de HTTPS

O acesso à interface web foi configurado utilizando um certificado autoassinado e o HTTPS nativo do Grafana.

### 3.1. Nome DNS

O nome definido para acesso à interface foi:

```text
grafana.aguiar.com.br
```

### 3.2. Criação do diretório para os certificados

**Onde executar:** VM do Grafana.

```bash
sudo mkdir -p /etc/grafana/ssl
```

### 3.3. Geração do certificado autoassinado

**Onde executar:** VM do Grafana.

Foi utilizado o OpenSSL para gerar o certificado e a chave privada.

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/grafana/ssl/grafana.key \
-out /etc/grafana/ssl/grafana.crt \
-subj "/CN=grafana.aguiar.com.br" \
-addext "subjectAltName=DNS:grafana.aguiar.com.br"
```

O certificado foi gerado com validade de 365 dias, incluindo o nome DNS no campo Subject Alternative Name (SAN).

### 3.4. Configuração de proprietário e permissões

**Onde executar:** VM do Grafana.

O proprietário dos arquivos foi definido como o usuário e grupo `grafana`.

```bash
sudo chown grafana:grafana /etc/grafana/ssl/grafana.crt /etc/grafana/ssl/grafana.key
```

As permissões foram configuradas para permitir a leitura do certificado e restringir o acesso à chave privada.

```bash
sudo chmod 644 /etc/grafana/ssl/grafana.crt
sudo chmod 600 /etc/grafana/ssl/grafana.key
```

### 3.5. Configuração do Grafana para utilizar HTTPS

**Onde executar:** VM do Grafana.

Editar o arquivo de configuração:

```bash
sudo vim /etc/grafana/grafana.ini
```

Localizar a seção `[server]` e alterar o parâmetro:

```ini
protocol = http
```

Para:

```ini
protocol = https
```

Configurar também os caminhos do certificado e da chave privada:

```ini
cert_file = /etc/grafana/ssl/grafana.crt
cert_key = /etc/grafana/ssl/grafana.key
```

Os demais parâmetros da seção `[server]` devem ser preservados, evitando duplicar configurações existentes.

### 3.6. Reinicialização do serviço

**Onde executar:** VM do Grafana.

Após salvar as alterações, reiniciar o serviço para aplicar a configuração:

```bash
sudo systemctl restart grafana-server
```

### 3.7. Acesso à interface

O endereço utilizado para acessar o Grafana é:

```text
https://grafana.aguiar.com.br:3000
```

![Grafana acessado por HTTPS](../screenshots/grafana-https.png)

Por utilizar um certificado autoassinado, o navegador pode apresentar um aviso de segurança até que o certificado seja reconhecido como confiável pelo cliente.

## 4. Configuração do firewall

### 4.1. Acesso à interface do Grafana

**Onde executar:** VM do Grafana.

A porta TCP 3000 foi liberada por meio de uma regra restrita ao endereço IPv4 do computador Windows.

Regra configurada:

```text
rule family="ipv4" source address="IP_DO_WINDOWS" port port="3000" protocol="tcp" accept
```

Essa regra permite o acesso à interface web somente a partir do computador cliente autorizado.

### 4.2. Comunicação com a API do Zabbix

**Onde executar:** VM do Zabbix.

Para permitir que o Grafana consulte a API do Zabbix, foi liberado o acesso à porta TCP 8080, restringindo a origem ao endereço IPv4 da VM do Grafana.

Regra configurada:

```text
rule family="ipv4" source address="IP_DA_VM_GRAFANA" port port="8080" protocol="tcp" accept
```

Essa liberação permite a comunicação HTTPS entre o Grafana e a API do servidor Zabbix.

### 4.3. Resumo das portas utilizadas

| Porta TCP | Máquina virtual | Finalidade |
|---|---|---|
| 3000 | Grafana | Acesso à interface web |
| 8080 | Zabbix | Acesso HTTPS à interface e à API |

As regras de firewall restringem o acesso às origens autorizadas, evitando a exposição desnecessária dos serviços na rede.

## 5. Integração com o Zabbix

Para consultar as métricas coletadas pelo Zabbix, foi instalado o plugin `alexanderzobnin-zabbix-app`, versão 6.12.0.

A instalação e habilitação do plugin foram realizadas pela própria interface web do Grafana.

### 5.1. Configuração da fonte de dados

Foi adicionada uma fonte de dados do tipo Zabbix, utilizando o endereço da API do servidor:

```text
https://zabbix.aguiar.com.br:8080/api_jsonrpc.php
```

A comunicação ocorre por HTTPS. Não foi necessária a instalação ou cópia do certificado do Zabbix na VM do Grafana.

### 5.2. Validação da integração

Após configurar a fonte de dados, foi executado o teste de conexão pela opção **Save \& Test**.

O teste foi concluído com sucesso, retornando a versão da API:

```text
Zabbix API version 7.0.32
```

## 6. Dashboards de monitoramento

Foram criados dashboards para visualizar métricas do ambiente monitorado, incluindo:

- **CPU:** utilização do processador.

- **Memória RAM:** consumo de memória.

- **Armazenamento:** percentual de espaço utilizado no sistema de arquivos.

- **Rede:** tráfego de entrada e saída da interface de rede.

As informações são consultadas por meio da integração entre Grafana e Zabbix.

## 7. Resultado

Ao final da configuração, o Grafana ficou disponível por HTTPS, com acesso à interface web restrito pelo firewall e integrado à API do Zabbix 7.0.

O ambiente permite visualizar métricas coletadas pelo Zabbix em dashboards centralizados, complementando a estrutura de monitoramento do laboratório.
