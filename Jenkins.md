### Jenkins

O Jenkins é um serviço de automação escrito em Java (necessário instalar JDK), amplamente utilizado para CI/CD. Possui a opção de instalar diversos plugins para parte de linguagens/frameworks e segurança, seu uso é de forma simples, devido a sua interface amigável, instalação tranquila, suporte a scripts e sem a utilização de banco de dados.

### _Conceitos_

<ul>
     <li> <b>CI - Continuous integration</b>: Toda change criada, deverá ser testada, exemplo, cada commit no repositório dispara uma série de testes, sempre que o código for modificado, pode conter build em aplicações como exemplo em Java ou não em casos de aplicações Python;
</li>
     <li> <b>CD - Continuous delivery</b>: Um passo após o CI, sempre que o código é testado ele também será disponibilizado em um ambiente, requer passo manual de aprovação humana;</li>
     <li> <b>CD - Continuous deployment</b>: Idem ao anterior mas sem atividade humana</li>
</ul>

Como o Jenkins não tem permissão para rodar comandos docker, é necessário inserir o user do jenkins no grupo docker: <br>
`$ usermod -aG docker jenkins`

### _Integração com SonarQube_

Instalar o plugin SonarQube Scanner. Ir em Gerenciar Jenkins >> Gerenciar Plugins. Após ir em configurar o Sistema >> Sonarqube server, inserir a url, http://192.168.1.6:9000. Adicionar uma chave, vai no Sonarqube que nas configurações de admin, na aba segurança e gerar um novo Token, no tipo da chave no Jenkins, usar Secret text

Por fim, ir nas configuraçẽos globais do Jenkins, e em SonarQube Scanner, desabilitar a opção de instalação automática e inserir o caminho de onde está instalado o scanner “/opt/sonar-scanner” 
