### Docker

É um processo executado no Sistema Operacional, isolado de todos os outros processos(CPU, Memória, rede, disco e etc).O Isolamento permite separar as dependências da aplicação(ex: versão do Java, libs de SO, etc..). Com isso, ajuda na manutenção de muitas aplicações em um mesmo host, o que dificulta a operação.

### _Vantagens_

<ul>
   <li> <b> Consumo</b> - Baixo de Hardware, portabilidade, o mesmo container pode ser utilizado desde a máquina de desenvolvimento até a produção; </li>
   <li> <b>Reusabilidade</b> - É possível utilizar o mesmo container para diversos ambientes;</li>
   <li> <b>Micro Serviços</b> - Aderente à arquitetura de microservices</li>
</ul>

### _Arquitetura_

<ul>
   <li> <b> Imagens</b> - Pacote com todo o sistema de arquivos e dependências(Libs de S.O, processos que serão executados, kernel e etc); </li>
   <li> <b>Container</b> - É um processo que executa a imagem, a imagem é imutável mesmo após um container ser iniciado;</li>
   <li> <b>Registry</b> - Repositório de imagens, Exemplo: Docker Hub</li>
</ul>

### _Conceitos Básicos_

<ul>
   <li><b> Dockerfile</b> - Arquivo texto simples com formato de script utilizado para criar a imagem docker; </li>
   <li><b>Docker Build</b> -Executado para criar imagem de container, necessário um DockerFile, Ex: $ docker build -t getting-started .   </li>
   <li><b>Docker Run</b> - Comando executado para iniciar um container, Ex:$ docker run -dp 3000:3000 getting-started</li>
   <li><b>Docker Pull</b> - Download da imagem docker do registry, Exemplo:$ docker pull debian</li>
</ul>

### _Hands On_

_Aplicação NodeJS com Docker_

Subir o container do redis-server <br>
`$ docker run –name redis-server -d redis`

No caso o -d serve para rodar o container em background

Verificar os logs do container <br>
`$ docker logs -f redis-server`

Criar a comunicação entre containers <br>
`$ docker network create devops`

Verificar as redes criadas <br>
`$ docker network ls`

Para rodar os containers na mesma rede <br>
`$ docker run - -net devops - -name redis-server -d redis`

Rodar o container da aplicação node com o forward da porta 8080 para 8081 utilizando a rede devops criada anteriormente para realizar a comunicação com o container redis <br> 
`$ docker run - -net devops -p 8080:8081 -d devops/node-app`

Verificar os containers que estão rodando <br>
`$ docker ps `

Verificar os containers que estão ativos, porém não estão rodando <br>
`$ docker ps -a`

<u> <i> Teste da aplicação NodeJS </i> </u> <br>
`$ curl http://localhost:8080/`

_Utilizando Volumes_

Quando for necessário armazenar dados que não possam ser perdidos: <br>
`$ docker run -i -t -v /root/upload-images:/upload-images ubuntu:16.04`

Nesse caso utilizamos o -i para utilizar interação 

### _Revisão_

`$ docker build -t node-app .`-> Criar um container baseado nas configurações do Dockerfile, definindo uma tag
<br>
`$ docker run –name node-app -d node-app` -> Rodando o container node-app, através da imagem node-app utilizando o -d para subir em background
<br>
`$ docker run –net devops -p 8080:8081 –name node-app -d node-app` -> Sobe o container e cria o forward da porta 8080 para 8081, assim é possível testar utilizando localhost:8080

