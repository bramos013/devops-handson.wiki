### Vagrant

Antes de começar, é importante ressaltar alguns pontos:
<ul>
    <li> É importante adicionar no <i>.gitignore</i> o arquivo <i>.vagrant</i>, devido o mesmo conter conteúdo sensível;</li>
    <li> Tomar muito cuidado quando utilizar o comando <b>$ vagrant destroy</b>, pois o mesmo destrói a vm sem a possibilidade de recuperação do conteúdo;</li>
    <li> Após alterar o script de provisionamento,exemplo: Instalar um httpd, e posteriormente querer instalar um mysql, é necessário destruir a máquina, pois o script roda somente no deploy da máquina;</li>
    <li> A instalação do módulo <i>vbguest</i> auxilia na instalação de drivers de rede, áudio e etc;</li>
    <li> Os forward de portas devem ser sempre acima da 1024, visto que as portas abaixo são derivadas do S.O;</li>
    <li> Sempre quando realizar alteração no <i>Vagrantfile</i>, é necessário rodar <b> $ vagrant reload</b>;</li>
</ul>

### _Hands On_

Instalar o plugin <i>vbguest</i> na versão 0.21:
<b>$ vagrant plugin install vagrant-vbguest --plugin-version 0.21</b>

Com a utilização do plugin <i>vbguest</i> é possível realizar o sincronismo dos arquivos que estão no seu computador local para o diretório na VM.

<ul>
    <li>Utilizar script de provisionamento;
         <ul>
              <li> Instalar Apache; </li>
              <li> Cópia de arquivos - página HTML;</li>
         </ul>
    </li>
    <li> Forward de porta para Apache; </li>
    <li> Utilização share padrão /vagrant </li>
</ul>

<p> Ao final, deveremos ter uma VM rodando o Linux Centos 7, configurada no endereço local(127.0.0.1:8080), juntamente com a abertura de uma página simples em HTML. </p>

### _Comandos utilizados_

`$ vagrant plugin install vagrant-vbguest --plugin-version 0.21 `- Necessário realizar download do plugin para utilização no lab;<br>
`$ vagrant init` - Irá iniciar o vagrant e criar um arquivo Vagrantfile padrão;<br>
`$ vagrant up `- Irá carregar o arquivo Vagrantfile com todas as configurações;<br>
`$ vagrant status`- Verificar o status da VM;<br>
`$ vagrant ssh `- Realiza o acesso a VM via SSH;<br>

`
