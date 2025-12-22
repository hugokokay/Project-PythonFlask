# Projeto Python Flask

Este é um projeto simples de aplicação web usando Flask, um framework web para Python.

## Descrição

A aplicação Flask fornece uma API básica ou interface web. (Adapte conforme necessário para descrever sua app específica.)

## Pré-requisitos

Antes de começar, certifique-se de que você tem os seguintes itens instalados e configurados:

- Python 3.7 ou superior
- AWS CLI instalado e configurado com suas credenciais AWS
- EB CLI (Elastic Beanstalk Command Line Interface) instalado: `pip install awsebcli`
- Uma conta AWS ativa

## Instalação Local

1. Clone este repositório:
   ```
   git clone https://github.com/hugokokay/Project-PythonFlask.git
   cd Project-PythonFlask
   ```

2. Crie um ambiente virtual (opcional, mas recomendado):
   ```
   python -m venv .venv
   source .venv/bin/activate  # No Windows: .venv\Scripts\activate
   ```

3. Instale as dependências:
   ```
   pip install -r requirements.txt
   ```

4. Execute a aplicação localmente:
   ```
   python app.py
   ```
   Acesse em http://localhost:5000 (ou a porta configurada).

## Deploy na AWS Elastic Beanstalk usando AWS CLI / EB CLI

O Elastic Beanstalk facilita o deploy de aplicações web na AWS. Usaremos a EB CLI para gerenciar o deploy.

### Passo 1: Configurar AWS CLI

Se ainda não configurou, instale e configure o AWS CLI:

1. Instale AWS CLI: [Instruções oficiais](https://aws.amazon.com/cli/)
2. Configure suas credenciais:
   ```
   aws configure
   ```
   Insira sua Access Key ID, Secret Access Key, região padrão (ex: us-east-1) e formato de saída (json).

### Passo 2: Instalar EB CLI

```
pip install awsebcli
```

### Passo 3: Inicializar o Elastic Beanstalk

No diretório do projeto:

```
eb init
```

- Selecione a região AWS onde deseja implantar.
- Escolha o nome da aplicação (pode ser o nome do projeto).
- Selecione Python como plataforma.
- Confirme se deseja usar CodeCommit (geralmente não).

Isso criará um arquivo `.elasticbeanstalk/config.yml` com as configurações.

### Passo 4: Criar o Ambiente

```
eb create nome-do-ambiente
```

- Substitua `nome-do-ambiente` por um nome único para seu ambiente (ex: flask-app-env).
- Escolha o tipo de ambiente (single instance ou load balanced).
- Aguarde a criação do ambiente (pode levar alguns minutos).

### Passo 5: Deploy da Aplicação

```
eb deploy
```

Isso fará o upload do código e implantará na EB.

### Passo 6: Verificar o Deploy

Após o deploy, obtenha a URL do ambiente:

```
eb status
```

Acesse a URL fornecida para verificar se a aplicação está rodando.

### Comandos Úteis

- Ver logs: `eb logs`
- Abrir no navegador: `eb open`
- Atualizar código e re-deploy: Faça mudanças, commit no git, então `eb deploy`
- Terminar ambiente: `eb terminate`

## Estrutura do Projeto

- `app.py`: Arquivo principal da aplicação Flask.
- `requirements.txt`: Dependências Python.
- `instance/`: Diretório para dados da instância (ex: banco de dados local).
- `__pycache__/`: Cache Python (ignorado no git).

## Notas Adicionais

- Certifique-se de que `app.py` é o ponto de entrada correto. Para Flask no EB, o arquivo deve ser nomeado `application.py` ou especificado em um Procfile.
- Se usar banco de dados, configure variáveis de ambiente ou use RDS.
- Monitore custos na AWS, pois EB pode gerar cobranças.

Para mais informações, consulte a [documentação do AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html).