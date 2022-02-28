### Ansible

<p>É uma ferramenta Open-Source, para orquestração e gerenciamento de configuração. Também conhecido como IaC(Infra As Code). Serve para automatização e padronização de configuração de hosts virtuais (VM e bare metal), possui uma arquitetura simples.</p>

### _Arquitetura_

<ul>
  <li> Possuem 2 tipos de máquinas, Control Node e Managed Hosts, o Control é a máquina no qual configuramos o ansible e executamos remotamente todo a configuração dos hosts virtuais, já os Managed são os hosts virtuais no qual serão configurados através do Control Node;
</li>
  <li> Na Control Machine, fica a instalação do Ansible;</li>
  <li> Dentro da Control Node, temos o Host Inventory no qual é um arquivo de texto com os IP’s mapeados da vm’s que desejamos configurar;</li>
  <li> A comunicação é efetuada via SSH;</li>
  <li> Não é necessário instalar agent no managed host.</li>
</ul>

<b>Core Modules </b>  - Executam a maioria das atividades de administrador do S.O, exemplo: Criar usuários/diretórios, ativar/desativar aplicativos;<br>
<b>Custom Modules </b>- São módulos que são criados por nós, desenvolvido em PY;<br>
<b>Playbooks </b>- Arquivos YAML, com os passo a passo do que será configurado nos hosts virtuais;<br>
<b>Plugins </b>- Extensão de funcionalidades(exemplo envio de e-mails, mensagens e etc);<br>
<b>Host Inventory </b>- É o arquivo de texto com a lista de hosts/ips que serão gerenciados pelo Ansible;<br>
<b>Ansible Galaxy </b>- É o local onde podemos pegar roles(tarefas) já desenvolvidas pela comunidade, semelhante ao Docker Hub.

### _Papéis e Requisitos_

<b>Control Node </b>- É acessado por um DevOps(Sysadmin) e inicializam as operações através do Control Node;<br>
<u>Requisitos</u> 
<ul>
  <li> Python 2.7,3.5 ou superior;</li>
  <li> Sistema Linux, Mac, não tem suporte a Windows, por isso não é recomendado utilizar Windows em ambiente de produção;</li>
</ul>
<b>Managed Host </b>- Login, instalação dos módulos e execução dos comandos remotamente;<br>
<u>Requisitos</u> 
<ul>
  <li> SSH habilitado;</li>
  <li> Python 2.4 ou superior;</li>
</ul>

### _Arquitetura do Lab_
<ul>
    <li> <b>Controle Nod:</b> Ansible e playbooks</li>
    <li> <b>APP01</b>
         <ul>
              <li> Java - OpenJDK-Notes App(REST);</li>
              <li> Maven</li>
         </ul>
    </li>
    <li> <b>DB01:</b> MySQL</li>
</ul>

<b><u>Servidores: control-node, app01 e db01</u></b>

<div> Todos os hosts terão configuração de rede privada, configurados com seus devidos hostnames, aplicado configuração de forward port para a aplicação 8080 - app01 e  configuração de forward port para a db 3306 - app01, e por fim nstalação do Ansible no control-node
</div>

<div> Após realizado este provisionamento, é para termos 3 servidores criados, todos com comunicação entre eles, pode ser realizado também o mapeamento dos endereços no arquivo hosts do control-node:

192.168.1.2 control-node <br>
192.168.1.3 app01 <br> 
192.168.1.4 db01
</div>

E no arquivo /etc/ansible/hosts, podemos criar grupos para os servidores: <br>
`$ cat /etc/ansible/hosts `
[apps]<br>
app01<br>
[dbs]<br>
db01<br>

<u> _Correção de relação de confiança(Acesso via SSH entre os servidores)_ </u>

Criar dentro da control_node uma chave SSH, com o comando ``$ ssh-keygen``. Copiar a id_rsa.pub e inserir em arquivos de provisionamento para liberar o acesso. Caso já tenha provisionado as VMS, acessar o diretório no qual encontra o arquivo Vagrantfile e rodar   `$ vagrant reload - - provision`. Para verificar se tudo ocorreu certo, basta rodar `$ ansible -m ping all`

### Playbooks

São arquivos de configuração baseado em YAML, com sequência de passos realizados de forma remotamente pelo Ansible

Rodar um playbook
`$ ansible-playbook nome.yml`

Rodar um playbook sem executar
`$ ansible-playbook nome.yml –check `

Pratica Don’t repeat yourself(DRY)

<i><u> Teste API: </u></i>

INSERT: `curl -H “Content-Type:application/json” –data @note.json http://api01:8080/api/notes` <br>
LIST: `curl http://app01:8080/api/notes` <br>
DELETE: `curl -x DELETE -H “Content-Type:application/json” http://app01:8080/api/notes/1`

