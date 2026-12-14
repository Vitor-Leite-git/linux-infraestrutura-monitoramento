\# Instalação e configuração do Zabbix Server 7.0



\## 1. Visão geral



Este documento apresenta o processo de instalação e configuração do Zabbix Server 7.0 em um ambiente de laboratório baseado no Oracle Linux 9.



O Zabbix é uma plataforma de monitoramento de código aberto utilizada para acompanhar a disponibilidade, o desempenho e o estado de diferentes componentes de uma infraestrutura de TI.



Neste laboratório, o Zabbix Server foi instalado em uma máquina virtual dedicada ao monitoramento. O Grafana também foi instalado nessa mesma máquina para permitir a criação de dashboards e a visualização das métricas coletadas.



O banco de dados MariaDB foi instalado em uma segunda máquina virtual, mantendo a separação entre o servidor de monitoramento e o servidor de banco de dados.



\### 1.1. Componentes utilizados



| Componente | Versão |

|---|---|

| Sistema operacional | Oracle Linux 9 |

| Zabbix Server | 7.0.32 |

| Nginx | 1.20.1 |

| PHP | 8.0.30 |

| Grafana | 13.3.2 |

| MariaDB | 10.5.29 |



\### 1.2. Organização do ambiente



O laboratório utiliza duas máquinas virtuais:



\- \*\*Servidor de monitoramento:\*\* executa o Zabbix Server, Nginx, PHP e Grafana.

\- \*\*Servidor de banco de dados:\*\* executa o MariaDB e o Zabbix Agent 2.



Essa arquitetura permite separar o serviço de monitoramento do banco de dados, simulando uma organização comum em ambientes de infraestrutura.



\### 1.3. Documentação oficial



A instalação do Zabbix utiliza como referência a documentação oficial da versão 7.0:



\[Zabbix 7.0 — Installation from packages](https://www.zabbix.com/documentation/7.0/en/manual/installation/install\_from\_packages)



\## 2. Seleção e instalação dos componentes



Para a instalação, foi utilizada a documentação oficial do Zabbix 7.0, selecionando as opções compatíveis com o ambiente do laboratório:



\- \*\*Versão:\*\* Zabbix 7.0.

\- \*\*Sistema operacional:\*\* Oracle Linux 9.

\- \*\*Banco de dados:\*\* MySQL.

\- \*\*Servidor Web:\*\* Nginx.



A seleção dessas opções forneceu as orientações e os pacotes necessários para instalar o Zabbix Server e disponibilizar sua interface Web.



A instalação contemplou os seguintes componentes:



\- Zabbix Server: responsável pelo processamento das informações de monitoramento.

\- Zabbix Frontend: interface Web utilizada para administrar e visualizar o ambiente.

\- Zabbix Agent 2: componente utilizado para coletar informações dos equipamentos monitorados, quando instalado nos respectivos hosts.

\- Nginx e PHP: componentes necessários para disponibilizar e processar a interface Web.



O banco de dados MariaDB foi instalado separadamente em outra máquina virtual. Sua instalação e configuração serão detalhadas em `04-mariadb/README.md`.



\## 3. Configuração inicial do Zabbix Server



Após a instalação, foi necessário configurar o Zabbix Server para utilizar o banco de dados MariaDB hospedado na segunda máquina virtual.



Essa integração envolve parâmetros de conexão, permissões de acesso e comunicação entre os servidores.



As configurações de banco de dados e os ajustes necessários para permitir essa comunicação serão apresentados nas etapas seguintes do projeto.



\## 4. Inicialização e validação do serviço



Após a instalação e configuração inicial, o serviço Zabbix Server foi iniciado e habilitado para inicialização automática junto ao sistema operacional.



\*\*Onde executar: VM do Zabbix\*\*



Para habilitar a inicialização automática:



```bash

sudo systemctl enable zabbix-server

```



Para iniciar o serviço:



```bash

sudo systemctl start zabbix-server

```



Para verificar seu estado:



```bash

sudo systemctl status zabbix-server

```



O estado `active (running)` indica que o serviço está ativo e em execução.



Essa validação permite confirmar que o processo principal do Zabbix Server está funcionando no sistema operacional.



\## 5. Configuração da interface Web



Para disponibilizar a interface Web do Zabbix, foi utilizado o Nginx como servidor Web, em conjunto com o PHP para processamento da aplicação.



\### 5.1. Componentes utilizados



\- \*\*Nginx 1.20.1:\*\* responsável por receber as requisições HTTP/HTTPS e disponibilizar a interface Web.

\- \*\*PHP 8.0.30:\*\* responsável pelo processamento dos componentes PHP da interface do Zabbix.



\### 5.2. Disponibilização da interface Web



O Nginx foi configurado para disponibilizar a interface Web do Zabbix por meio da porta TCP 8080.



Essa configuração permite que o computador cliente acesse a interface do servidor de monitoramento pelo navegador.



A configuração detalhada do Nginx, incluindo o nome do servidor, os certificados e os parâmetros de HTTPS, será apresentada nas próximas etapas.



\## 6. Configuração do nome de acesso à interface Web



Inicialmente, a interface Web do Zabbix foi acessada pelo endereço IP do servidor, utilizando a porta TCP 8080.



Posteriormente, foi definido o nome `zabbix.aguiar.com.br` para facilitar o acesso à aplicação.



\### 6.1. Resolução local do nome



Como não havia acesso administrativo ao serviço DNS para criar um registro para o domínio utilizado no laboratório, foi realizada uma configuração local no computador cliente Windows.



\*\*Onde executar: computador cliente (Windows)\*\*



Arquivo utilizado:



```text

C:\\Windows\\System32\\drivers\\etc\\hosts

```



Nesse arquivo, foi associada a identificação do servidor Zabbix ao seu endereço IPv4.



Essa configuração permite que o Windows resolva o nome `zabbix.aguiar.com.br` localmente, sem depender de um registro DNS público ou corporativo.



Após essa configuração, o acesso passou a ser realizado pelo endereço:



```text

http://zabbix.aguiar.com.br:8080

```



\*\*Observação:\*\* a alteração do arquivo `hosts` afeta somente o computador onde foi realizada. Ela não cria nem modifica um registro em um servidor DNS.



\## 7. Configuração do certificado digital autoassinado



Para habilitar o acesso HTTPS à interface Web do Zabbix, foi utilizado um certificado digital autoassinado, gerado localmente com o OpenSSL.



Um certificado autoassinado é aquele assinado pela própria entidade que o criou, sem a validação de uma autoridade certificadora (CA).



Ele permite estabelecer uma conexão criptografada, mas não possui confiança automática nos navegadores, podendo gerar avisos de segurança durante o acesso.



\### 7.1. Criação do diretório para os certificados



\*\*Onde executar: VM do Zabbix\*\*



```bash

sudo mkdir -p /etc/nginx/ssl

```



O comando cria o diretório destinado ao armazenamento do certificado digital e da chave privada utilizados pelo Nginx.



\### 7.2. Definição das permissões do diretório



\*\*Onde executar: VM do Zabbix\*\*



```bash

sudo chmod 700 /etc/nginx/ssl

```



Restringe o acesso ao diretório, permitindo que somente o proprietário tenha permissão de leitura, gravação e execução.



\### 7.3. Geração do certificado autoassinado



\*\*Onde executar: VM do Zabbix\*\*



```bash

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/zabbix.key -out /etc/nginx/ssl/zabbix.crt -subj "/C=BR/ST=SP/L=Sao Paulo/O=Aguiar/OU=TI/CN=zabbix.aguiar.com.br" -addext "subjectAltName=DNS:zabbix.aguiar.com.br"

```



O comando utiliza o OpenSSL para gerar simultaneamente a chave privada e o certificado autoassinado.



Principais parâmetros utilizados:



\- `req`: inicia o processo de criação de uma solicitação ou certificado.

\- `-x509`: gera diretamente um certificado no formato X.509.

\- `-nodes`: gera a chave privada sem senha de proteção.

\- `-days 365`: define a validade do certificado em 365 dias.

\- `-newkey rsa:2048`: gera uma nova chave RSA de 2048 bits.

\- `-keyout`: define o caminho onde a chave privada será armazenada.

\- `-out`: define o caminho onde o certificado será armazenado.

\- `-subj`: informa os dados de identificação do certificado, incluindo o nome do servidor.

\- `-addext`: adiciona a extensão Subject Alternative Name (SAN), identificando o domínio utilizado no acesso.



Foram gerados dois arquivos:



\- `zabbix.key`: chave privada utilizada na configuração do Nginx.

\- `zabbix.crt`: certificado digital apresentado durante a conexão HTTPS.



\### 7.4. Definição das permissões dos arquivos



\*\*Onde executar: VM do Zabbix\*\*



Permissões da chave privada:



```bash

sudo chmod 600 /etc/nginx/ssl/zabbix.key

```



Permissões do certificado:



```bash

sudo chmod 644 /etc/nginx/ssl/zabbix.crt

```



A chave privada recebe permissões restritas, enquanto o certificado pode ter permissão de leitura para outros usuários.



\### 7.5. Verificação do certificado gerado



\*\*Onde executar: VM do Zabbix\*\*



```bash

sudo openssl x509 -in /etc/nginx/ssl/zabbix.crt -noout -subject -dates -ext subjectAltName

```



O comando permite verificar as informações de identificação, o período de validade e o nome DNS associado ao certificado.



\### 7.6. Configuração do certificado no Nginx



Após gerar o certificado autoassinado, foi necessário configurar o Nginx para utilizar os arquivos criados anteriormente.



O arquivo de configuração utilizado foi:



```text

/etc/nginx/conf.d/zabbix.conf

```



\*\*Onde executar: VM do Zabbix\*\*



O arquivo foi aberto para edição utilizando o editor `vim`:



```bash

sudo vim /etc/nginx/conf.d/zabbix.conf

```



Dentro do bloco `server`, foram adicionadas as seguintes diretivas:



```nginx

ssl\_certificate     /etc/nginx/ssl/zabbix.crt;

ssl\_certificate\_key /etc/nginx/ssl/zabbix.key;

```



Essas diretivas informam ao Nginx onde estão localizados o certificado digital e a chave privada utilizados na conexão HTTPS.



Também foi alterada a diretiva de escuta da porta 8080:



Configuração anterior:



```nginx

listen 8080;

```



Configuração após a alteração:



```nginx

listen 8080 ssl;

```



O parâmetro `ssl` habilita o atendimento de conexões HTTPS nessa porta.



\### 7.7. Validação da configuração do Nginx



\*\*Onde executar: VM do Zabbix\*\*



Após as alterações, a configuração foi validada com:



```bash

sudo nginx -t

```



Esse comando verifica a sintaxe dos arquivos de configuração e identifica possíveis erros antes de aplicar as alterações.



Após a validação, o serviço Nginx foi recarregado para aplicar a configuração:



```bash

sudo systemctl reload nginx

```



A recarga permite aplicar as alterações sem realizar uma interrupção completa do serviço.



\### 7.7. Validação do acesso HTTPS



Após a configuração do certificado digital e do Nginx, a interface Web do Zabbix passou a ser acessada utilizando HTTPS.



Endereço de acesso:



```text

https://zabbix.aguiar.com.br:8080

```



A comunicação utiliza TLS para proteger os dados transmitidos entre o navegador e o servidor Web.



Como foi utilizado um certificado autoassinado, o navegador pode apresentar um aviso de segurança informando que o certificado não é reconhecido por uma autoridade certificadora confiável.



Esse aviso está relacionado à confiança do certificado e não significa, por si só, que a comunicação HTTPS esteja sem criptografia.



!\[Interface Web do Zabbix acessada por HTTPS](../screenshots/zabbix-https.png)

