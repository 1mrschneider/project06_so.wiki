# Instalando os componentes necessários
#### 1. No computador destinado ao `servidor` instale o pacote `nfs-kernel-server`, ele permitirá que você compartilhe seus diretórios.
**Faça a instalação com o comando:**

    sudo apt install nfs-kernel-server

Você deve obter esta saída no terminal: **PRINT DA TELA**
> Recomendamos que você atualize seu índice de pacotes local antes da instalação, faça isso com o comando `sudo apt-update`

#### 2. Crie o diretório de compartilhamento no `servidor`
Compartilharemos um diretório no computador destinado ao `servidor`, caso deseje compartilhar mais de um diretório basta repetir os passos deste tópico com demais diretórios.

**Crie o diretório com o comando:**

    sudo mkdir /intranet

Com esse comando você está criando um diretório chamado `intranet` na sua pasta pessoal do Ubuntu.

> OBS: Os diretórios montados via NFS não fazem parte do sistema no qual eles estão montados. Por padrão, o servidor NFS recusa a executar operações que requerem privilégios de superusuário. Esta restrição padrão significa que os superusuários no `cliente` não podem gravar arquivos como root, reatribuir a posse, ou executar quaisquer outras tarefas de superusuário na montagem NFS.
> 
> No entanto, existem usuários confiáveis no sistema `cliente` que precisam realizar essas ações no sistema de arquivos montado, mas não precisam de acesso de superusuário no `servidor`. Você pode configurar o servidor NFS para que permita isso, embora essa ação introduza um elemento de risco, pois esse usuário poderia obter acesso root todo o sistema de host.

#### 3. 

