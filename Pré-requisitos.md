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
