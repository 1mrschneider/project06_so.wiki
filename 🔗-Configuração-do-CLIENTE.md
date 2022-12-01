# Agora que o `servidor` está configurado e está servindo seus compartilhamentos, vamos preparar o `cliente`.

### 1. No `cliente` vamos instalar o pacote `nfs-common`, que proporciona funcionalidade NFS sem incluir os componentes de servidor.

**Faça a instalação com o comando:**

    sudo apt install nfs-common

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/notebook-install_nfs_common.png|alttext=Instalação do pacote nfs-common]]

> Recomendamos que você atualize seu índice de pacotes local antes da instalação, faça isso com o comando `sudo apt-update`

### 2. Crie o diretório de acesso no `cliente`
Para tornar os compartilhamentos remotos disponíveis no `cliente`, precisamos montar os diretórios que queremos compartilhar no `servidor` em diretórios vazios no `cliente`.

**Crie o diretório com o comando:**

    sudo mkdir /media/intranet

Com esse comando, você está criando um diretório chamado `/media/intranet` na pasta raíz do Ubuntu.

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/notebook-mkdir_intranet.png|alttext=Criação da pasta /media/intranet]]

> Como estamos criando o diretório com o comando `sudo`, o mesmo pertence ao usuário root do `servidor`. 

> NOTA: Evite a perda de arquivos importantes! Caso queria utilizar um diretório já existente no `cliente` certifique-se de que o diretório está vazio, caso contrário os arquivos deste diretório serão ocultados assim que você montar o compartilhamento NFS.

### 3. Montando os diretórios no `cliente`
Após criar o diretório podemos montar ele usando o endereço IP do nosso `servidor`.

**Faça isso com o comando:**

    sudo mount servidor_ip:/intranet /media/intranet

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/sudo_mount_intranet2.png|alttext=Montagem na pasta /media/intranet]]

> Lembre-se de substituir `servidor_ip` pelo endereço IP correspondente ao `servidor`.

> Esse comando montará o diretório de compartilhamento do `servidor` no `cliente`. 

**Verifique se ele foi montado com sucesso. Faça isso com um comando `df -h`:**

    df -h

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/df-h.png|alttext = Uso do comando df -h]]

### 4. Montando os diretórios remotos do NFS durante a inicialização do sistema
Para montar os compartilhamentos NFS remotos automaticamente na inicialização adicione-os ao arquivo `/etc/fstab` no `cliente`.

**No `cliente`, Abra este arquivo `/etc/fstab` com privilégios root em seu editor de texto:**

    sudo nano /etc/fstab

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/notebook-etc_fstab_vazio.png|alttext = Arquivo /etc/fstab]]

**Adicione uma linha para cada diretório de compartilhamento. Elas se parecerão com isto:**

    servidor_ip:/intranet /media/intranet nfs rw 0 0

> Lembre-se de substituir `servidor_ip` pelo endereço IP correspondente ao `servidor`.

Exemplo de configuração:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/notebook-etc_fstab_cheio.png|alttext = Após a edição do arquivo /etc/fstab]]

> Após isso o cliente irá montar automaticamente as partições remotas na inicialização do sistema, embora possa levar algum tempo para estabelecer a conexão e para que os compartilhamentos fiquem disponíveis.

### 5. Testando o acesso NFS
Após configurar tudo, podemos testar o sistema gravando um arquivo no diretório compartilhado.

Faça isso com o comando:

    sudo touch /media/intranet/arquivo.test

> Esse comando cria um arquivo no diretório compartilhado `/media/intranet` chamado `arquivo.test`

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/sudo_touch.png|alttext=Criação do arquivo com o comando touch]]

**Verifique a posse do arquivo com o comando:**

    ls -l /media/intranet/arquivo.test

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/ls-l.png|alttext=Permissões do arquivo com ls -l]]

### 6. Desmontando um compartilhamento NFS
Caso não queira mais que o diretório remoto esteja montado no `cliente`, você pode desmontá-lo e ele erá removido da estrutura de diretórios do compartilhamento.

**Faça isso com o comando:**

    sudo umount /media/intranet

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/unmount_intranet.png|alttext=Desmontando a pasta /media/intranet]]

> Esse comando irá desmontar o diretório de compartilhamento do `servidor` no `cliente`. 

**Verifique se ele foi desmontado com sucesso. Faça isso com um comando `df -h`:**

    df -h

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Cliente%20(Notebook)/df-h_unmount.png|alttext=Comando após desmontar]]

# Tudo pronto! Confira nossos testes [aqui](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes) 😁 