### Docker Swarm

### _Conceitos_

<ul>
     <li> Prover alta disponibilidade </li>
     <li> Orquestração de Containers</li>
     <li> Cluster nativo(built in Docker)</li>
     <li> Simples, fácil instalação</li>
     <li> Limitado comparado com outras ferramentas, exemplo K8S e etc..</li>
</ul>

Responsável por fazer a orquestração dos containers em caso de indisponibilidade de uma máquina que possua o container

### _Arquitetura_

<ul>
     <li> <b>Nodes</b>: Instâncias de docker engine que participam de um cluster swarm; </li>
     <li> <b>Manager Node</b>: Executam a orquestração e gerenciamento de um cluster(somente um manager por cluster);</li>
     <li> <b>Worker Node</b>: Recebe e executa tarefas disparadas pelo manager, o manager node também é um worker node(default); </li>
     <li> <b>Service</b>: Definição de tarefas para serem executadas no manager ou worker nodes.</li>
     <li> <b>Task</b>: Processo executado dentro do container;</li>
     <li> <b>Load Balancer</b>: Expor services disponíveis para o “mundo externo”</li>
</ul>

### _HandsON_ 

<b> _Criando o cluster_ </b>

Inicializar o cluster swarm através do manager, no qual será gerado um TOKEN <br>
`$ docker swarm init –advertise-addr 192.168.1.2`

Inserir o TOKEN gerado e rodar o comando nos hosts worker1 e 2 <br> 
`$ docker swarm join –token <TOKEN> 192.168.1.2:2377`

No host manager, podemos verificar os nodes do cluster <br> 
`$ docker node ls `

Iniciar um serviço no cluster, o publish é utilizado para expor a porta para fora do cluster <br>
`$ docker service create –name demo –publish 80:80 nginx`

Listar os services <bR>
`$ docker service ls`

Listar detalhes do service <br>
`$ docker service ps demo`

Escalar o service <br>
`$ docker service scale demo=3`

Visualizar o serviço distribuído no cluster <br>
`$ docker service ps demo`

Abrir a página do Nginx para teste <b> http://localhost:8090 </b>

