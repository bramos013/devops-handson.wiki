### Git

<p> É um gerenciador de mudanças de documentos/arquivos, semelhante a um snapshot de uma VM, geralmente essas mudanças são chamadas de versões.  O motivador para utilizar o versionamento é facilitar o rollback em caso de ocorrer algum erro ou falha após um commit. Com isso também é possível tornar o código colaborativo e registrar tudo o que foi alterado, além de manter um backup local para todos os desenvolvedores.</p> 

### _Conceitos_
<ul>
    <li>Repositório local e remoto; </li>
    <li>Commit no repositório local; </li>
    <li>Push/Pull repositório no remoto(Servidor); </li>
    <li>Desenvolvimento não linear(Branch) </li>
</ul>

_Branch_

<p>São facilmente criadas através de um comando em poucos segundos, podemos organizar o código em múltiplos branches tanto local como remoto. A master branch sempre irá conter o projeto em produção.</p>

### _Comandos básicos_

_Criação do repositório_
<br>`$ git init` - Criar o repositório<br>

_Executa alterações_
<br>`$ git status`- Utilizado para verificar o status do repositório;
<br>`$ git add` - Adiciona um arquivo para commitar;
<br>`$ git commit` - Finalização da alteração, pronto para enviar ao repositório remoto<br>

_Sync entre os repositórios_
<br>`$ git add origin` - Adiciona uma origem do repositório remoto;
<br>`$ git push` - Envia para o repositório remoto;
<br>`$ git pull` - Recebe o conteúdo do repositório remoto<br>

_Desenvolvimento paralelo_
<br>`$ git branch` - Cria uma nova branch;
<br>`$ git merge` - Mesclar os códigos em um único código

### _Personal Access Token_
<b>Settings</b> >> <b> Developer settings </b> >> <b> Personal access tokens </b>

O próprio token será a senha quando solicitado

### _HandsON_
`$ echo "# devops-handson"` - Cria um arquivo README;
<br>`$ git init` - Inicia um repositório local;
<br>`$ git add README.md` - Adiciona o arquivo para a stage;
<br>`$ git commit -m "first commit"` - Informa um resumo para finalizar o commit;
<br>`$ git branch -M main` - Cria uma branch; 
<br>`$ git remote add origin https://github.com/bramos013/devops-handson.git` - Adiciona o repositório remoto;
<br>`$ git push -u origin main`  - Envia do servidor local para o remoto na nova branch
