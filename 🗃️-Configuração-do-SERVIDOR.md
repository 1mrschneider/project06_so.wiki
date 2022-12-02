# Instalando os componentes necessários
### 1. No computador destinado ao `servidor`, instale o pacote `nfs-kernel-server`. Ele permitirá que você compartilhe seus diretórios.
**Faça a instalação com o comando:**

    sudo apt install nfs-kernel-server

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-install_nfs_kernel_server.png|alt=Instalação do pacote nfs-kernel-server]]

> Recomendamos que você atualize seu índice de pacotes local antes da instalação, faça isso com o comando `sudo apt update`

### 2. Crie o diretório de compartilhamento no `servidor`
Compartilharemos um diretório no `servidor`. Caso deseje compartilhar mais de um diretório, basta repetir os passos deste tópico com os demais diretórios.

**Crie o diretório com o comando:**

    sudo mkdir /intranet

Com esse comando, você está criando um diretório chamado `intranet` na pasta raíz do Ubuntu.

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-mkdir_intranet.png|alt=Criação da pasta /intranet]]

> Como estamos criando o diretório com o comando `sudo`, o mesmo pertence ao usuário root do `servidor`. 

**NOTA:** Os diretórios montados via NFS não fazem parte do sistema no qual eles estão montados. Por padrão, o servidor NFS recusa a executar operações que requerem privilégios de superusuário. Esta restrição padrão significa que os superusuários no `cliente` não podem gravar arquivos como root, reatribuir a posse, ou executar quaisquer outras tarefas de superusuário na montagem NFS. No entanto, existem usuários confiáveis no sistema `cliente` que precisam realizar essas ações no sistema de arquivos montado, mas não precisam de acesso de superusuário no `servidor`. O servidor NFS pode ser configurado para permitir isso, no entanto, não é recomendável, já que essa ação introduz um elemento de risco, onde o usuário poderia obter acesso root de todo o sistema do `servidor`. 

### 3. Configurando as exportações NFS no `servidor`
Em seguida, acesse o arquivo de configuração do NFS para configurar o compartilhamento desses recursos.

**No `servidor`, abra o arquivo `/etc/exports` em seu editor de texto com privilégios root usando o comando abaixo:**

    sudo nano /etc/exports

Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-exports_vazio.png|alttext=Abrindo o arquivo /etc/exports]]

> Ao abrir o arquivo você verá comentários mostrando a estrutura geral de cada linha de configuração. A sintaxe é a seguinte:
> 
> `diretório_a_ser_compartilhado`    `cliente`(`opção_de_compartilhamento_1`,`opção_de_compartilhamento_2`,`opção_de_compartilhamento_3`,`...`,`opção_de_compartilhamento_N`)

**Crie uma linha para cada um dos diretórios que planeja compartilhar. Certifique-se de trocar o espaço reservado `cliente_ip` pelo endereço IP correspondente ao `cliente`:**

    /intranet ip_cliente (rw,sync,no_subtree_check,no_root_squash)

> Quando terminar de fazer as alterações no arquivo, salve com `CTRL + O` e feche com `CTRL + X`.
 
Você deve obter esta saída no terminal: 

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-etc_exports.png|alttext=Edição do arquivo /etc/exports]]

Desta forma a pasta terá leitura e escrita com atualização automática.

> Aqui está uma lista do que cada uma dessas opções significa (você pode configurar seus diretórios de acordo com suas preferências):
> 
> `rw`: essa opção fornece ao computador do cliente tanto o acesso à leitura quanto gravação no volume.
> 
> `sync`: essa opção obriga o NFS a gravar alterações no disco antes de responder. Isso resulta em um ambiente mais estável e consistente, uma vez que a resposta reflete o estado real do volume remoto. No entanto, isso também reduz a velocidade das operações de arquivos.
> 
> `no_subtree_check`: essa opção impede a verificação de subárvore, que é um processo onde o host deve verificar se o arquivo está de fato disponível na árvore exportada para cada pedido. Isso pode causar muitos problemas quando um arquivo é renomeado enquanto o cliente tem ele aberto. Em quase todos os casos, é melhor desativar a verificação de subárvore.
> 
> `no_root_squash`: por padrão, o NFS traduz as solicitações de um usuário root remotamente como um usuário sem privilégios no servidor. Isso foi usado como medida de segurança para evitar que uma conta root no cliente utilize o sistema de arquivos do host como root. A opção `no_root_squash` desativa esse comportamento para certos compartilhamentos.

### 4. Configurando permissões do diretório
Iremos **negar** as permissões para todos os clientes e em seguida, daremos permissão apenas para o cliente desejado.

**Acesse o arquivo `hosts.deny` com o comando:**

    sudo nano /etc/hosts.deny

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-hosts_deny_vazio.png|alttext=Abrindo o arquivo /etc/hosts.deny]]

**E adicione esta linha ao final do arquivo:**

    ALL: portmap, lockd, mountd, rquotad

> Quando terminar de fazer as alterações no arquivo, salve com `CTRL + O` e feche com `CTRL + X`.
 
Como a imagem abaixo:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-hosts_deny.png|alttext=Configuração do arquivo /etc/hosts.deny]]

Agora vamos dar as permissões para os `clientes` desejados

**Acesse o arquivo `hosts.allow` com o comando:**

    sudo nano /etc/hosts.allow

Você deve obter esta saída no terminal:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-hosts_allow_vazio.png|alttext=Abrindo o arquivo /etc/hosts.allow]]

**E adicione esta linha ao final do arquivo:**

    cliente_ip: portmap, lockd, mountd, rquotad

> Quando terminar de fazer as alterações no arquivo, salve com `CTRL + O` e feche com `CTRL + X`. 

> Lembre-se de substituir `cliente_ip` pelo endereço IP correspondente ao `cliente`.

Como a imagem abaixo:

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-hosts_allow.png|alttext=Configuração do arquivo /etc/hosts.allow]]

**Em seguida, para tornar os compartilhamentos disponíveis nos `clientes` que você configurou, reinicie o servidor NFS com o comando:**

    sudo /etc/init.d/nfs-kernel-server restart

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-nfs_kernel_server.png|alttext=Reinício do servidor NFS]]

# Continue a configuração no [lado `cliente`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE)! 😎


