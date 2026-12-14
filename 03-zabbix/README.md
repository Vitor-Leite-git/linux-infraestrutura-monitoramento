# Instalação e configuração do Zabbix Server 7.0

## 1. Visão geral

Este documento apresenta a instalação e configuração do Zabbix Server 7.0 em um ambiente de laboratório baseado no Oracle Linux 9.

O Zabbix é uma plataforma de monitoramento de código aberto utilizada para acompanhar a disponibilidade, o desempenho e o estado de componentes de uma infraestrutura de TI.

Neste laboratório, o Zabbix Server e o Grafana foram instalados na mesma máquina virtual. O banco de dados MariaDB foi instalado em uma segunda máquina virtual, mantendo a separação entre o servidor de monitoramento e o servidor de banco de dados.

### 1.1. Componentes utilizados

| Componente | Versão |
|---|---|
| Sistema operacional | Oracle Linux 9 |
| Zabbix Server | 7.0.32 |
| Nginx | 1.20.1 |
| PHP | 8.0.30 |
| Grafana | 13.3.2 |
| MariaDB | 10.5.29 |

### 1.2. Organização do ambiente

O laboratório utiliza duas máquinas virtuais:

- **Servidor de monitoramento:** executa o Zabbix Server, Nginx, PHP e Grafana.

- **Servidor de banco de dados:** executa o MariaDB e o Zabbix Agent 2.

Essa arquitetura permite separar o serviço de monitoramento do banco de dados, simulando uma organização comum em ambientes de infraestrutura.

### 1.3. Documentação oficial

A instalação do Zabbix utiliza como referência a documentação oficial da versão 7.0:

[Zabbix 7.0 — Installation from packages](https://www.zabbix.com/documentation/7.0/en/manual/installation/install_from_packages)

## 2. Seleção e instalação dos componentes

A instalação do Zabbix Server foi baseada na documentação oficial, utilizando as seguintes opções:

- **Versão:** Zabbix 7.0

- **Sistema operacional:** Oracle Linux 9

- **Banco de dados:** MySQL

- **Servidor Web:** Nginx

Foram utilizados os seguintes componentes no ambiente:

| Componente | Finalidade |
|---|---|
| Zabbix Server | Responsável pelo processamento dos dados de monitoramento. |
| Zabbix Frontend | Interface Web para administração e visualização das informações. |
| Zabbix Agent 2 | Coleta informações do sistema operacional e disponibiliza métricas para monitoramento. |
| Nginx | Servidor Web responsável por disponibilizar a interface do Zabbix. |
| PHP | Tecnologia utilizada pelo frontend do Zabbix. |
| MariaDB | Banco de dados utilizado para armazenar as informações do Zabbix. |

O MariaDB foi instalado em uma máquina virtual separada. O Zabbix Agent 2 também foi instalado nessa máquina para permitir o monitoramento do servidor de banco de dados.

A instalação e configuração do MariaDB são documentadas separadamente em `04-mariadb/README.md`.

## 3. Configuração inicial do Zabbix Server

Após a instalação dos componentes, o Zabbix Server foi configurado para utilizar o MariaDB instalado na máquina virtual dedicada ao banco de dados.

A configuração da conexão é realizada no arquivo:

```bash

/etc/zabbix/zabbix_server.conf

```

Nesse arquivo, são definidos os parâmetros necessários para a conexão com o banco de dados, incluindo:

- **DBHost:** endereço do servidor MariaDB.

- **DBName:** nome do banco de dados utilizado pelo Zabbix.

- **DBUser:** usuário responsável pelo acesso ao banco.

- **DBPassword:** senha do usuário do banco de dados.

Os valores de endereço, usuário e senha foram definidos de acordo com a configuração do ambiente e não são publicados neste repositório.

As etapas de instalação, criação do banco, configuração do usuário e restrições de acesso estão documentadas em `04-mariadb/README.md`.

## 4. Inicialização e validação do serviço

Após concluir a configuração do Zabbix Server, o serviço foi habilitado para iniciar automaticamente com o sistema e iniciado manualmente.

**Onde executar:** VM do Zabbix.

Habilitar a inicialização automática:

```bash

sudo systemctl enable zabbix-server

```

Iniciar o serviço:

```bash

sudo systemctl start zabbix-server

```

Verificar o estado do serviço:

```bash

sudo systemctl status zabbix-server

```

O comando `status` permite verificar se o serviço está em execução e consultar informações sobre seu estado.

A validação confirmou que o serviço Zabbix Server estava ativo no ambiente.

## 5. Configuração da interface Web

A interface Web do Zabbix foi disponibilizada por meio do Nginx, utilizando PHP para executar o frontend da aplicação.

Componentes utilizados:

- **Nginx 1.20.1:** responsável por receber e processar as requisições HTTP/HTTPS.

- **PHP 8.0.30:** utilizado na execução do frontend do Zabbix.

A interface Web foi configurada para utilizar a porta TCP 8080.

A configuração do Nginx foi realizada no arquivo:

```bash

/etc/nginx/conf.d/zabbix.conf

```

A validação do acesso à interface Web e a configuração do nome de acesso são apresentadas na próxima seção.

## 6. Configuração do nome de acesso à interface Web

Inicialmente, a interface Web do Zabbix foi acessada utilizando o endereço IPv4 do servidor e a porta TCP 8080.

Posteriormente, foi definido o nome `zabbix.aguiar.com.br` para facilitar o acesso à aplicação.

Como não havia acesso administrativo a um servidor DNS, a resolução desse nome foi configurada localmente no arquivo `hosts` do Windows.

**Onde executar:** computador cliente Windows.

Arquivo utilizado:

```text

C:\\Windows\\System32\\drivers\\etc\\hosts

```

Foi adicionada uma entrada associando o nome `zabbix.aguiar.com.br` ao endereço IPv4 da VM do Zabbix.

Essa configuração permite que o computador cliente resolva o nome localmente, sem criar ou modificar um registro DNS público.

O acesso inicial à interface foi realizado pelo endereço:

```text

http://zabbix.aguiar.com.br:8080

```

## 7. Configuração do certificado digital autoassinado

Para habilitar o acesso HTTPS à interface Web do Zabbix, foi criado um certificado digital autoassinado utilizando o OpenSSL.

Um certificado autoassinado permite estabelecer uma conexão criptografada por TLS, mas não possui uma cadeia de confiança reconhecida automaticamente pelos navegadores. Por isso, o navegador pode apresentar um aviso de segurança durante o acesso.

### 7.1. Criação do diretório para os certificados

**Onde executar:** VM do Zabbix.

Criar o diretório destinado ao armazenamento do certificado e da chave privada:

```bash

sudo mkdir -p /etc/nginx/ssl

```

O diretório `/etc/nginx/ssl` será utilizado para armazenar os arquivos necessários à configuração HTTPS do Nginx.

### 7.2. Definição das permissões do diretório

Restringir o acesso ao diretório:

```bash

sudo chmod 700 /etc/nginx/ssl

```

A permissão `700` permite acesso completo somente ao proprietário do diretório.

### 7.3. Geração do certificado e da chave privada

O OpenSSL foi utilizado para gerar um certificado autoassinado e sua respectiva chave privada.

**Onde executar:** VM do Zabbix.

```bash

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/zabbix.key -out /etc/nginx/ssl/zabbix.crt -subj "/C=BR/ST=SP/L=Sao Paulo/O=Aguiar/OU=TI/CN=zabbix.aguiar.com.br" -addext "subjectAltName=DNS:zabbix.aguiar.com.br"

```

Principais parâmetros utilizados:

- `req -x509`: gera um certificado autoassinado.

- `-nodes`: gera a chave privada sem criptografia por senha.

- `-days 365`: define a validade do certificado em 365 dias.

- `-newkey rsa:2048`: cria uma nova chave RSA de 2048 bits.

- `-keyout`: define o caminho de saída da chave privada.

- `-out`: define o caminho de saída do certificado.

- `-subj`: informa os dados de identificação do certificado.

- `-addext`: adiciona a extensão Subject Alternative Name (SAN), associando o certificado ao nome `zabbix.aguiar.com.br`.

Arquivos gerados:

| Arquivo | Finalidade |
|---|---|
| `/etc/nginx/ssl/zabbix.key` | Chave privada |
| `/etc/nginx/ssl/zabbix.crt` | Certificado digital |

### 7.4. Definição das permissões dos arquivos

Após a geração dos arquivos, foram definidas permissões específicas para proteger a chave privada e permitir a leitura do certificado.

**Onde executar:** VM do Zabbix.

Restringir o acesso à chave privada:

```bash

sudo chmod 600 /etc/nginx/ssl/zabbix.key

```

Definir as permissões do certificado:

```bash

sudo chmod 644 /etc/nginx/ssl/zabbix.crt

```

As permissões aplicadas são:

- **600:** somente o proprietário pode ler e modificar a chave privada.

- **644:** o proprietário pode ler e modificar o certificado, enquanto os demais usuários podem apenas lê-lo.

A chave privada deve permanecer protegida e não deve ser compartilhada ou publicada.

### 7.5. Verificação do certificado digital

Após a geração do certificado, foram verificadas suas informações para confirmar os dados de identificação, o período de validade e o nome associado.

**Onde executar:** VM do Zabbix.

```bash

sudo openssl x509 -in /etc/nginx/ssl/zabbix.crt -noout -subject -dates -ext subjectAltName

```

O comando apresenta:

- `-subject`: informações de identificação do certificado.

- `-dates`: datas de início e término da validade.

- `-ext subjectAltName`: nomes DNS associados ao certificado por meio da extensão SAN.

O certificado foi gerado para o nome `zabbix.aguiar.com.br`.

### 7.6. Configuração do Nginx para HTTPS

Com o certificado e a chave privada gerados, foi necessário configurar o Nginx para utilizá-los nas conexões HTTPS.

O arquivo de configuração utilizado foi:

```bash

/etc/nginx/conf.d/zabbix.conf

```

**Onde executar:** VM do Zabbix.

Abrir o arquivo de configuração:

```bash

sudo vim /etc/nginx/conf.d/zabbix.conf

```

Dentro do bloco `server`, foram adicionadas as diretivas que apontam para o certificado e a chave privada:

```nginx

ssl_certificate     /etc/nginx/ssl/zabbix.crt;

ssl_certificate_key /etc/nginx/ssl/zabbix.key;

```

Também foi alterada a diretiva de escuta da porta 8080:

```nginx

listen 8080 ssl;

```

A opção `ssl` habilita o uso de TLS nessa porta, permitindo que o Nginx aceite conexões HTTPS.

A configuração mantém a interface Web na porta TCP 8080, agora utilizando HTTPS.

### 7.7. Validação e recarga do Nginx

Após modificar o arquivo de configuração, foi realizada uma verificação da sintaxe antes de aplicar as alterações.

**Onde executar:** VM do Zabbix.

Testar a configuração:

```bash

sudo nginx -t

```

Esse comando verifica se os arquivos de configuração do Nginx apresentam erros de sintaxe.

Com a validação concluída com sucesso, recarregar o serviço para aplicar as alterações:

```bash

sudo systemctl reload nginx

```

A recarga aplica a nova configuração sem interromper completamente o serviço.

### 7.8. Validação do acesso HTTPS

Após a configuração e recarga do Nginx, foi realizado o acesso à interface Web do Zabbix utilizando HTTPS.

Endereço utilizado:

```text

https://zabbix.aguiar.com.br:8080

```

A conexão HTTPS utiliza TLS para criptografar a comunicação entre o navegador e o servidor Web.

Como foi utilizado um certificado autoassinado, o navegador apresenta um aviso informando que a autoridade certificadora não é reconhecida. Esse comportamento é esperado nesse tipo de certificado.

Após prosseguir com o aviso, a interface Web do Zabbix foi carregada corretamente.

### 7.9. Resultado

A configuração foi concluída com sucesso, permitindo o acesso à interface Web do Zabbix por meio de HTTPS na porta TCP 8080.

![Interface Web do Zabbix acessada por HTTPS](../screenshots/zabbix-https.png)

