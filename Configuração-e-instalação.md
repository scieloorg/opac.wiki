## Pré-requisitos:

- python 2.7
- servidor MongoDB (usuário e senha e porta podem ser definidos na configuração), com acesso para importar dump de dados inicial.
- a app faz envio de emails utilizando credenciais de alguma conta de email (e de preferência exclusiva para o site) conhecida pelo administrador do site.

## Instalação:

1. clonar o projeto: ``git clone git@github.com:scieloorg/opac.git``.
2. criar virtualenv: ``mkvirtualenv opac``.
3. instalar dependências: ``cd opac`` e ``pip install -r requirements.txt``.
   - caso de não poder instalar o pacote ``opac_schema`` ver as [instruções no README.rst do projeto](https://github.com/scieloorg/opac_schema/blob/master/README.rst#instalation)
4. criar arquivo de configurações locais (o novo arquivo não deve ser versionado): ``cp instance/config.py.template instance/config.py`` 
5. editar o arquivo con as configurações locais
  1. defini se vai rodar em modo DEBUG.
  2. mudar o ``SECRET_KEY`` por exemplo com [estas instruções](https://gist.github.com/geoffalday/2021517)
  3. mudar a configuração de acesso ao MongoDB (``MONGODB_SETTINGS``)
6. definir qual modo vai rodar:
  - desenvolvimento: ``export OPAC_CONFIG="config.development"``
  - produção: ``export OPAC_CONFIG="config.production"``
6. iniciar o servidor: ``python manager.py runserver``, ao acessar ao [http://localhost:5000](http://localhost:5000) deve aparecer um mensagem de erro indicando problemas de acesso ao banco de dados. Continue com a seção de configuração.

## Configuração:

### Banco de dados MongoDB:

O banco MongoDB armazena uma coleção de em particular (uma coleção se refere a um conjunto de periódicos), e esta coleção esta relaciona com periódicos, fascículos e artigos. A estrutura de cada um destes documentos é definida no projeto: [OPAC schema](https://github.com/scieloorg/opac_schema/).

1. obter um dump do banco e conhecer o acrônimo da coleção que esta nesse dump.
2. restaurar o dump e se for necessário ajustar a configuração do projeto ``MONGODB_SETTINGS`` @ ``opac/instance/config.py``

## Criar usuário via shell:
1. acessar o diretório do projeto: ``cd <PATH>/opac``.
2. ativar o virtualenv ``workon opac``.
3. criar o primeiro usuário: ``python manager.py create_superuser``.
  1. inserir um nove de email válido.
  2. inserir a senha, (não tem "echo" da entrada de dados).
  3. confirmar o email (``y``), caso contrario será enviado um email de confirmação ao email indicado do usuário.
4. Acessar al site ``http://localhost:5000/admin`` com  as credenciais do novo usuário.
5. Este novo usuário já pode criar novos usuário via interface web (``http://127.0.0.1:5000/admin/user/``).