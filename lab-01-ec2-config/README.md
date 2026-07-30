# LAB 01 - Configurando instancia EC2 na AWS

## Objetivo

Este lab é totalmente focado na documentação da configuração do EC2 da AWS, desde a criação da instancia, conexao via SSH e instalaçao de bibliotecas.

## Tecnologias

 - AWS EC2
 - Ubuntu Server
 - Nginx


## O que foi feito
Abaixo, será documentado o passo a passo de como foi realizado a criaçao e configuraçao da instancia EC2 juntamente com inicializaçao do NGINX.

### Configurações previas

Antes de realizar a criaçao da instancia em si, realizei a configuração da Key pair na aba de Network & Security.

Na pagina de configuração da Key Pair, é possivel criar ao clicar em "create key pair". Na aba de criação é possivel:

- Definir um nome para a Key Pair
- Selecionar o tipo (Nesse caso, foi RSA)
- Selecionar o formato da chave privada (.pem)

Apos a configuração, a Key Pair pode ser selecionada durante a criação da instancia EC2.
Sendo possivel salvar a chave no PC.

### Criaçao da instancia EC2 na AWS

Na pagina da EC2 na AWS, ao entrar em "Instancias" iniciei as configuração ao clicar em "Launch instances".

Ao entrar na pagina de configuração da instancia, é possivel definir:

- Nome ou tags para a instancia
- Definir a AMI que contem o sistema operacional da instancia
- Selecionar o tipo da instancia, que nesse caso foi o t3.micro (free tier)
- Seleçao da Key Pair, podendo criar uma nova ou selecionar uma existente 
(selecionei a criada anteriormente)
- Configuraçao da Network, utilizei a configuração padrão da AWS, apenas alterei algumas coisas:
    - [x] Allow SSH traffic from (My IP)
    - [x] Allow HTTPS from...
    - [x] Allow HTTP from...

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
Os dois ultimos comandos sao disponibilizados pela propria AWS.

## Dentro da instancia

Ao utilizar os dois comandos no terminal, tenho acesso a instancia da EC2 que criei, tendo total liberdade para criar e testar projetos dentro da nuvem.


### Brincando um pouco na instancia

Para testar o funcionamento correto, decidi utilizar o NGINX para rodar uma pagina web.

- Atualizei o sistema com o comando:

```bash
sudo apt upgrade && sudo apt update -y    # atualiza o sistema para as versoes atuais
```
- Instalei o NGINX  
```bash
sudo apt install nginx
```

- Verifiquei se baixou corretamente

```bash
sudo systemctl status nginx
```