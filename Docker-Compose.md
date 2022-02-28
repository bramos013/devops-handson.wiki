### Docker Compose

Baseado em arquivo do tipo YAML, o Docker Compose é sugerido quando a composição dos containers começa a se tornar mais difícil, é recomendado  para utilizar na execução de múltiplos contêineres, pois é realizado apenas um comando para subir todo o ambiente. Se encaixa no IAC como versionamento de infraestrutura e necessita de Dockerfile quando o build da imagem é necessário.

<u>Automação no processo de testes (CI)</u>

`$ docker-compose up -d` (subida do ambiente) <br>
`$ ./run-tests`(execução dos testes) <br>
`$ docker-compose down`(shutdown do ambiente)

### _Instalação _

`$ sudo curl -L “https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)” -o /usr/local/bin/docker-compose` <br>
`$ sudo chmod +x /usr/local/bin/docker-compose` <br>
`$ sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`

Para verificar se o Compose foi instalado corretamente: <br>
`$ docker-compose –version`

Para limpar instâncias e network não utilizado: <Br>
`$ docker system prune `

Para limpar os volumes <br>
`$ docker volume prune `

Para subir uma estrutura <br>
`$ docker-compose up -d`

Para desligar uma estrutura <br>
`$ docker-compose down`

