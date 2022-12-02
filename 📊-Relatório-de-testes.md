# Cópia de arquivos entre `servidor` e `cliente`
### As especificações do hardware utilizado durante os testes estão listadas [aqui](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto).
### NOTA: Todos os arquivos utilizados nos testes encontram-se no diretório `/project06_so/Arquivos/` deste repositório. 
> ### Você pode acessá-los clicando [aqui](https://github.com/1mrschneider/project06_so/tree/main/Arquivos).

Os testes a seguir foram realizados com o computador `cliente` em três condições diferentes de rede: wi-fi 4 (2.4 GHz), wi-fi 5 (5.0 GHz) e conexão cabeada. Ambos os computadores `cliente` e `servidor` estão conectados ao mesmo roteador, e muito próximos a ele, para garantir a maior força possível de sinal de wi-fi.

Para o teste de transferência de arquivo entre os computadores, foram utilizados arquivos dos seguintes tamanhos: 1 MB, 10 MB, 50 MB, 100 MB, 1 GB (1000 MB), 5 GB (5000 MB) e 10 GB (10000 MB). São arquivos de tamanho pré-determinado, cujo conteúdo é aleatório. Eles foram gerados com o seguinte comando:

`dd if=/dev/urandom of=pastadestino bs=1000000 count=tamanhodesejado`.

Uma distinção importante a ser esclarecida: quando nos referimos a unidades de armazenamento, normalmente pensamos nas suas capacidades como as unidades com potência de base 2, onde 1 kilobyte representa 1024 bytes, 1 megabyte representa 1024 kilobytes, e assim sucessivamente. Essa é a notação utilizada até hoje pelo Windows.

No entanto, os prefixos desse padrão estavam em desacordo com os `prefixos decimais` que já eram padronizados pelo **Sistema Internacional de Unidades** (SI), onde os prefixos kilo, mega, giga (e demais prefixos) são utilizados para denominar potências de base 10.

| Decimal | SI            |
|---------|---------------|
| 1000    | kB (kilobyte) |
| 1000<sup>2</sup>  | MB (megabyte) |
| 1000<sup>3</sup>  | GB (gigabyte) |
| 1000<sup>4</sup>  | TB (terabyte) |
| 1000<sup>5</sup>  | PB (petabyte) |

Pensando nisso, a **Comissão Eletrotécnica Internacional** (IEC) elaborou os **prefixos binários**, reconhecido por vários órgãos internacionais e também usado até hoje. 

| Binário| IEC            |
|---------|---------------|
| 1024    | KiB (kibibyte) |
| 1024<sup>2</sup>  | MiB (mebibyte) |
| 1024<sup>3</sup>  | GiB (gibibyte) |
| 1024<sup>4</sup>  | TiB (tebibyte) |
| 1024<sup>5</sup>  | PiB (pebibyte) |

Apesar de a diferença entre 1000 e 1024 parecer irrisória, quando falamos de arquivos grandes o suficiente, essa diferença passa a ser bastante significativa. 

### Conexão cabeada GbE (10/100/1000)

### Conexão Wi-Fi 5GHz

### Conexão Wi-Fi 2.4GHz
