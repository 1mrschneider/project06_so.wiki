* **[🔎  Sobre](https://github.com/1mrschneider/project06_so/wiki#-sobre)**

* **[📖 Introdução](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%96-Introdu%C3%A7%C3%A3o)**
  * **[O que é NFS?](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%96-Introdu%C3%A7%C3%A3o#o-que-%C3%A9-nfs)**
  * **[Intuito do guia](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%96-Introdu%C3%A7%C3%A3o#intuito-do-guia)**

* **[💻 Hardware utilizado](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto)**
  * **[Especificações do Servidor](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto#especifica%C3%A7%C3%B5es-do-servidor)**
  * **[Especificações do Cliente](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto#especifica%C3%A7%C3%B5es-do-cliente)**
  * **[Especificações da rede](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto#especifica%C3%A7%C3%B5es-da-rede)**
  * **[Demais especificações](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto#demais-especifica%C3%A7%C3%B5es)**

* **[⚙️ Pré-requisitos](https://github.com/1mrschneider/project06_so/wiki/%E2%9A%99%EF%B8%8F-Pr%C3%A9-requisitos)**

* **[🗃️ Configuração do SERVIDOR](https://github.com/1mrschneider/project06_so/wiki/🗃%EF%B8%8F-Configuração-do-SERVIDOR)**
  * **[1. Instalação do pacote `nfs-kernel-server`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%97%83%EF%B8%8F-Configura%C3%A7%C3%A3o-do-SERVIDOR#1-no-computador-destinado-ao-servidor-instale-o-pacote-nfs-kernel-server-ele-permitir%C3%A1-que-voc%C3%AA-compartilhe-seus-diret%C3%B3rios)**
  * **[2. Criando o diretório para compartilhamento](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%97%83%EF%B8%8F-Configura%C3%A7%C3%A3o-do-SERVIDOR#2-crie-o-diret%C3%B3rio-de-compartilhamento-no-servidor)**
  * **[3. Configurando as exportações NFS no `servidor`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%97%83%EF%B8%8F-Configura%C3%A7%C3%A3o-do-SERVIDOR#3-configurando-as-exporta%C3%A7%C3%B5es-nfs-no-servidor)**
  * **[4. Configurando permissões do diretório](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%97%83%EF%B8%8F-Configura%C3%A7%C3%A3o-do-SERVIDOR#4-configurando-permiss%C3%B5es-do-diret%C3%B3rio)**

* **[🔗 Configuração do CLIENTE](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE)**
  * **[1. Instalação do pacote `nfs-common`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#1-no-cliente-vamos-instalar-o-pacote-nfs-common-que-proporciona-funcionalidade-nfs-sem-incluir-os-componentes-de-servidor)**
  * **[2. Crie o diretório de acesso no `cliente`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#2-crie-o-diret%C3%B3rio-de-acesso-no-cliente)**
  * **[3. Montando os diretórios no `cliente`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#3-montando-os-diret%C3%B3rios-no-cliente)**
  * **[4. Montando os diretórios remotos do NFS durante a inicialização do sistema](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#4-montando-os-diret%C3%B3rios-remotos-do-nfs-durante-a-inicializa%C3%A7%C3%A3o-do-sistema)**
  * **[5. Testando o acesso NFS](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#5-testando-o-acesso-nfs)**
  * **[6. Desmontando um compartilhamento NFS](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%94%97-Configura%C3%A7%C3%A3o-do-CLIENTE#6-desmontando-um-compartilhamento-nfs)**

* **[📊 Relatório de testes](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes)**
  * **[Cópia de arquivos entre `servidor` e `cliente`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#c%C3%B3pia-de-arquivos-entre-servidor-e-cliente)**
  * **[Diferença de nomenclatura](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#diferen%C3%A7a-de-nomenclatura)**
  * **[Testes de transferência via conexão `Wi-Fi 4 (2.4 GHz)`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#testes-de-transfer%C3%AAncia-via-conex%C3%A3o-wi-fi-4-24-ghz)**
  * **[Testes de transferência via conexão `Wi-Fi 5 (5.0 GHz)`](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#testes-de-transfer%C3%AAncia-via-conex%C3%A3o-wi-fi-5-50-ghz)**
  * **[Testes de transferência via conexão cabeada `Gigabit` e cabo Cat5](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#testes-de-transfer%C3%AAncia-via-conex%C3%A3o-cabeada-gigabit-e-cabo-cat5)**
  * **[Em resumo...](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%93%8A-Relat%C3%B3rio-de-testes#em-resumo)**


* **[]()**
  * **[ ]()**
      * **[ ]()**


