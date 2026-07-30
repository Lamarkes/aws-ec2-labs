# LAB 01 - AWS EC2: Criação e Configuração Inicial

## Objetivo

Este lab é totalmente focado na documentação da criação da instância do EC2 da AWS, desde a configuração inicial, conexão via SSH e instalação de do NGINX.

## Tecnologias

 - AWS EC2
 - Ubuntu Server
 - Linux
 - OpenSSH
 - Nginx


## O que foi feito
Abaixo, será documentado o passo a passo de como foi realizado a criação e configuração da instância EC2 juntamente com inicializaçao do NGINX.

### Criação da Key Pair

Antes de realizar a criação da instância em si, realizei a configuração da Key pair na aba de Network & Security.

Na página de configuração da Key Pair, é possível criar ao clicar em "create key pair". Na aba de criação é possivel:

- Definir um nome para a Key Pair
- Selecionar o tipo (Nesse caso, foi RSA)
- Selecionar o formato da chave privada (.pem)

Apos a configuração, a Key Pair pode ser selecionada durante a criação da instancia EC2.
Sendo possível salvar a chave no PC.

### Configuração do Security Group
Utilizei a configuração padrão de Security Group que a AWS recomenda, apenas mudei algumas regras:

- [x] Allow SSH traffic... -> (My IP)
- [x] Allow HTTPS from...
- [x] Allow HTTP from...

### Criação da instancia EC2 na AWS

Na página da EC2 na AWS, ao entrar em "Instancias" iniciei as configuração ao clicar em "Launch instances".

Ao entrar na pagina de configuração da instancia, é possivel definir:

- Nome ou tags para a instancia
![Name](images/config-nome.png)
- Definir a AMI que contem o sistema operacional da instancia
![AMIs](images/config-amis.png)
- Selecionar o tipo da instancia, que nesse caso foi o t3.micro (free tier)
- Seleçao da Key Pair, podendo criar uma nova ou selecionar uma existente 
(selecionei a criada anteriormente)
![Key Pair](images/config-keypair.png)
- Configuraçao da Network, selecionei o Security Group criado anteriormente
- Na parte de configuraçao de armazenamento, deixei padrão (8 GB)

Por fim, iniciei a instancia ao clicar em "Launch instance"

## Conexão via SSH

Após confirmar que a instancia foi executada com sucesso no dashboard da AWS, acessei meu terminal para conectar na instancia.

### passo a passo da conexão:
- Ao selecionar a instancia, cliquei em "Connect"
- Executei o comando:

    ```bash
     chmod 400 nome-da-chave.pem  # no terminal 
     ```
- Apos isso, rodei o comando: 
    ```bash 
    ssh -i nome-da-chave.pen usuario@ip-do-servidor 
    ```
Os comandos acima podem ser obtidos diretamente pela opção Connect disponível no console da AWS.

## Dentro da instância
![instancia](images/na-maquina.png)

Ao utilizar os dois comandos no terminal, tenho acesso a instância da EC2 que criei, tendo total liberdade para criar e testar projetos dentro da nuvem.

### Brincando um pouco na instancia

Para testar o funcionamento correto, decidi utilizar o NGINX para rodar uma pagina web.

- Atualizei o sistema com o comando:

```bash
sudo apt upgrade
sudo apt update -y    # atualiza o sistema para as versoes atuais
```
![atualizando](images/atualizando.png)


- Instalei o NGINX  
```bash
sudo apt install nginx -y
```
![instalando nginx](images/nginx.png)
- Verifiquei se baixou corretamente

```bash
sudo systemctl status nginx
```

## Resultado

Após instalar e iniciar o Nginx, foi possível acessar a página padrão do servidor utilizando o endereço IP público da instância.

![pagina Nginx](images/pag-nginx.png)
