# Instalação de Ambiente de Produção no servidor CentOS com Circus:

## Pre-requisitos:

- S.O. CentOS versão 7 (x64)

## Habilitar EPEL e instalação de componentes básicos:

No terminal como root, digitar:

```
yum install epel-release
```

para ativar EPEL (Extra Packages for Enterprise Linux).

## Instalação dos componentes: nginx, pip, gcc, etc..

```
yum install python-pip python-devel gcc gcc-c++ nginx git libxslt-devel libxml2-devel
```

## Instalação de: virtualenv e virtualenvwrapper no home do root

- pip install virtualenv virtualenvwrapper
- criar um diretorio: ``mkdir -p /var/www/.virtualenvs``
- adicionar estas linhas no final do ~/.bashrc
```
export WORKON_HOME=/var/www/.virtualenvs
. /usr/bin/virtualenvwrapper.sh
```
- recarregar arquivo: source ~/.bashrc
- criar e destruir um virtualenv: ``mkvirtualenv test``, ``deactivate`` e ``rmvirtualenv test``


## Instalação do mongodb

Ter acesso a uma instância de mongo, caso não tenha ver documentação oficial para instalação: 
    https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/

## Criar as pastas definidas no modelo de implantação de apps

- ``mkdir -p /etc/circus/apps/``
- ``mkdir -p /etc/init/``
- ``mkdir -p /etc/scieloapps/``

##  Instalar o python no contexto do usuário root a fim de evitar conflitos com as dependências do Python do sistema

- ``mkdir  /root/local``

## Definir as variáveis de ambiente de execução local do Python, adicionar no ~/.bashrc
``` 
export PYTHONUSERBASE=/root/local
export PATH=$PATH:/root/local/bin
```

Importante: essa configuração altera o python no bash, portanto ao utilizar qualquer aplicação python estará sendo utilizado a aplicação python instalada no ``/root/loca/bin``. Essa comportamento é válido mesmo com um ambiente python isolado (enviroment), Ex.: suponhamos que esteja com um enviroment ativado e realize a instalação do chaussette e também esteja instalado o chaussette no python ``/root/local/bin`` ao executar o comando ``chausssette`` o binário que estará sendo executado será o chaussette do python ``/root/local/bin``.

## Instalar localmente o gerenciador de processos
    
``pip install --user circus circus-web chaussette``

## Arquivo de configuração do circus:

Criar o arquivo de configuração do Circus em /etc/circus/circusd.ini: ``vi /etc/circus/circusd.ini``
Conteúdo:
```
[circus]
include_dir = apps
logoutput = /var/log/circusd.log
loglevel = debug
statsd = True
httpd = True
httpd_host = 0.0.0.0
httpd_port = 11000

[env]
STDERR_CLASS = TimedRotatingFileStream
STDERR_TIME_FORMAT = %Y-%m-%d %H:%M:%S
STDERR_UTC = True
STDERR_ROTATE_WHEN = D
STDERR_ROTATE_INTERVAL = 1
SOCK_DIR = /var/run
LOG_DIR = /var/log
```

## Adicionar o circus como serviço no SO: 

Criar o arquivo: ``vi /etc/systemd/system/circus.service``
Conteúdo:
```
[Unit]
Description=Circus process manager
After=syslog.target network.target nss-lookup.target

[Service]
Type=simple
ExecReload=/root/local/bin/circusctl reload
ExecStart=/root/local/bin/circusd /etc/circus/circusd.ini
Restart=always
RestartSec=5
Environment="PYTHONPATH=/usr/lib64/python27.zip:/usr/lib64/python2.7:/usr/lib64/python2.7/plat-linux2:/usr/lib64/python2.7/lib-tk:/usr/lib64/python2.7/lib-old:/usr/lib64/python2.7/lib-dynload:/root/local/lib/python2.7/site-packages:/usr/lib64/python2.7/site-packages:/usr/lib/python2.7/site-packages"

[Install]
WantedBy=default.target
```

## Iniciar o serviço (systemd):
    
 systemctl --system daemon-reload
 
 systemctl start circus
 
Importante:
 
 Se tudo ocorreu como deveria, à partir deste momento é possível acessar http://host_do_servidor:11000 para acessar a interface de administração remota de processos, caso não consiga visualizar limpe as regras de firewall utilizando o comando: iptables -F
 


## Gerenciamento de processos

Criar arquivo de configuração para o processo: ``vi /etc/circus/apps/opac.ini``

Adicionar o conteúdo: 
```
[watcher:opac]
name = opac
cmd = chaussette
args = --fd $(circus.sockets.opacwebapp) --backend gevent manager.app
use_sockets = True
numprocesses = 3
virtualenv = /var/www/.virtualenvs/opac/
copy_env = True
uid = ngnix
gid = ngnix

stderr_stream.class = $(circus.env.STDERR_CLASS)
stderr_stream.filename = $(circus.env.LOG_DIR)/opac.log
stderr_stream.time_format = $(circus.env.STDERR_TIME_FORMAT)
stderr_stream.utc = $(circus.env.STDERR_UTC)
stderr_stream.rotate_when = $(circus.env.STDERR_ROTATE_WHEN)
stderr_stream.rotate_interval = $(circus.env.STDERR_ROTATE_INTERVAL)

[socket:opacwebapp]
path = $(circus.env.SOCK_DIR)/opac.sock
family = AF_UNIX
umask = 000

[env:opacwebapp]
OPAC_CONFIG = config.production
```

## Criamos o virtualenv para o projeto

- executar: ``mkvirtualenv opac``

Nos próximos pasos para ativar ou desativar o ambiente, utilize:

- para ativar o ambiente: ``workon opac``
- para desativar o ambiente: ``deactivate``

## Instalação da aplicação

- ativar o virtualenv: ``workon opac``
- baixar o arquivo de requirements: ``curl -fsSL https://raw.githubusercontent.com/scieloorg/opac/master/requirements.txt -o /tmp/opac_requirements.txt``
- instalar os requirements: ``pip install -r /tmp/opac_requirements.txt``

### Configuração da aplicação:

#### Criando arquivo de configuração:
- criar o diretorio: ``mkdir -p /var/www/.virtualenvs/opac/var/app-instance``
- copiar arquivo de configuração a partir do template: ``cp /var/www/.virtualenvs/opac/src/opac/instance/config.py.template /etc/scieloapps/opac_config.py``
- editar as configurações (ver abaixo)
- criar link simbólico: ln -s /etc/scieloapps/opac_config.py /var/www/.virtualenvs/opac/var/app-instance/config.py

#### Editando arquivo de configuração:
Editar o arquivo ``/etc/scieloapp/opac_config.py``, configurar as seções: 
- setar o modo debug em falso: ``DEBUG=False``
- Ajustar as credenciais de envio de email.
- Ajustar as credenciais da conexão com mongodb e nome do banco (Ex.: db name = homolog_prod_opac)
- Ajustar o caminho para criar o banco de dados SQLite (Ex.: /var/www/.virtualenvs/opac/src/opac/data)
- Gerar um novo valor para SECRET_KEY, seguindo este script: https://gist.github.com/jfunez/873c78890d55354739c8
- Modificar as permissões para que o usuário nginx consiga acessar os estáticos e outro arquvos: ``chown nginx:nginx -R /var/www/.virtualenvs/opac/src/opac/``

#### Testando a configuração:

- ativamos o ambiente: ``workon opac``
- executamos o chaussette: ``chaussette manager:main``

As etapas executadas foram: 
1. O carregamento do contexto do ambiente virtual da aplicação; 
2. Obtenção do manifesto de instalação da aplicação (declaração concreta); 
3. Instalação dos pacotes.

## Configuração do Nginx

- editamos o arquivo de configuração: ``vi /etc/nginx/conf.d/opac.conf``
- conteúdo do arquivo:
```
upstream opac {
    server unix:/var/run/opac.sock fail_timeout=20;
}

server {
    listen 80;
    server_name homolog.opac.scielo.org;    
    access_log /var/log/opac/access.log;
    error_log  /var/log/opac/error.log;
    
    location ^~ /static/ {
        root /var/www/opac/app;
    }

    location / {
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_pass http://opac;
        }
}
```

