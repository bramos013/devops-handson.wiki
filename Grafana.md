### Grafana

Ferramenta opensource para visualização de dados, suporte a criação de dahsboards, queries, alertas e etc. Integração com Prometheus
Dahsboard pré configurados para Prometheus

### _Instalação_

Podemos rodar utilizando o container <br>
`$ docker run -d -p 3000:3000 –name grafana grafana/grafana:latest`

Acessar via ip configurado 192.168.1.6:3000

Instalação do dashboard pré configurado https://grafana.com/grafana/dashboards/?search=node

Ir no github, pegar o .json atualizado…
Ir em + >> import >> campo de texto colar >> importar >> subir a url  e save & test

**Criar teste de máquina** <br>
`$ yum install -y epel-release` <br>
`$ yum install -y stress `
