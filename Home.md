# 🔎 Sobre
Este guia é destinado para instalação dos softwares necessários para a utilização do NFS no Ubuntu 22.04.1 LTS (Jammy Jellyfish) e analise dos dados obtidos. Ele contem todas as instruções para a montagem e operação de duas NFS (servidor e cliente).

**Dica: Use os tópicos na lateral direita do Wiki para navegar entre as páginas 😉**

# 📖 Introdução
## O que é NFS?
NFS, ou Network File System, é um protocolo de sistema distribuído de arquivos que permite a montagem de diretórios remotos no seu servidor. Isso permite gerenciar o espaço de armazenamento em um local diferente e gravar nesse espaço a partir de vários clientes. O NFS fornece uma maneira relativamente padronizada e de bom desempenho para acessar sistemas remotos através de uma rede e funciona bem em situações onde os recursos compartilhados precisam ser acessados regularmente.

## Pré-requisitos
Foram utilizados dois computadores neste guia, um deles compartilhando seu sistema de arquivos com o outro, para reproduzir este cenário você precisará de dois computadores com: 
* Ubuntu 22.04.1 LTS (Jammy Jellyfish);
* Usuário com privilégios sudo; 
* Uma rede privada.

Ao longo do guia, chamaremos o computador que compartilha seus diretórios de **`servidor`** e o computador que monta esses diretórios de **`ciente`**. 
Você também precisará saber o endereço IP de ambos.
> Endereço IP facilmente obtido com o comando `ifconfig`

> Dúvida? Acesse [Como utilizar o comando **ifconfig**](https://www.linuxforce.com.br/comandos-linux/comandos-linux-comando-ifconfig/).

Ao longo do guia, vamos nos referir a esses endereços IP como **`servidor_ip`** e **`cliente_ip`**. Substitua-os com o endereço IP correspondente.
