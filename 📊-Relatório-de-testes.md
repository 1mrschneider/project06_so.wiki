# Cópia de arquivos entre `servidor` e `cliente`
### As especificações do hardware utilizado durante os testes estão listadas [aqui](https://github.com/1mrschneider/project06_so/wiki/%F0%9F%92%BB-Hardware-utilizado-no-projeto).
### NOTA: Todos os arquivos utilizados nos testes encontram-se no diretório `/project06_so/Arquivos/` deste repositório. 
> ### Você pode acessá-los clicando [aqui](https://github.com/1mrschneider/project06_so/tree/main/Arquivos).

Os testes a seguir foram realizados com o computador `cliente` em três condições diferentes de rede: wi-fi 4 (2.4 GHz), wi-fi 5 (5.0 GHz) e conexão cabeada. Ambos os computadores `cliente` e `servidor` estão conectados ao mesmo roteador, e muito próximos a ele, para garantir a maior força possível de sinal de wi-fi nos dois primeiros testes.

Para o teste de transferência de arquivo entre os computadores, foram criados arquivos de tamanho pré-determinado, cujo conteúdo é aleatório. Como podemos ver na foto logo abaixo, eles foram gerados com o seguinte comando:

`dd if=/dev/urandom of=pastadestino bs=1000000 count=tamanhodesejado`

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Servidor%20(PC)/pc-gerando_arquivos_dd.png|alttext=Geração de arquivos de tamanhos pré-determinados]]

## Diferença de nomenclatura

Antes de prosseguirmos com o resultado dos testes, uma importante diferença de padrões deve ser mencionada: quando nos referimos a unidades de armazenamento, normalmente pensamos nas suas capacidades como as unidades com potência de base 2, onde 1 kilobyte representa 1024 bytes, 1 megabyte representa 1024 kilobytes e assim sucessivamente.

No entanto, os prefixos desse padrão estavam em desacordo com os `prefixos decimais` que já eram padronizados pelo **Sistema Internacional de Unidades** (SI), onde os prefixos kilo, mega, giga (e demais prefixos) são utilizados para denominar potências de base 10.

| Decimal | SI            |
|---------|---------------|
| 1000    | kB (kilobyte) |
| 1000<sup>2</sup>  | MB (megabyte) |
| 1000<sup>3</sup>  | GB (gigabyte) |
| 1000<sup>4</sup>  | TB (terabyte) |
| 1000<sup>5</sup>  | PB (petabyte) |

Pensando nisso, a **Comissão Eletrotécnica Internacional** (IEC) elaborou os `prefixos binários`, reconhecido por vários órgãos internacionais e também usado até hoje. 

| Binário| IEC            |
|---------|---------------|
| 1024    | KiB (kibibyte) |
| 1024<sup>2</sup>  | MiB (mebibyte) |
| 1024<sup>3</sup>  | GiB (gibibyte) |
| 1024<sup>4</sup>  | TiB (tebibyte) |
| 1024<sup>5</sup>  | PiB (pebibyte) |

A diferença entre 1000 e 1024 parece irrisória, mas quando falamos de arquivos grandes o suficiente, essa diferença passa a ser bastante significativa.

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Miscel%C3%A2nea/512%20GB%20SSD.png|alttext = Informações do SSD do servidor]]

Como podemos ver na foto acima, o SSD do computador `servidor` possui `512,11 GB` de capacidade. No prefixo binário, são `476,939 GiB`, uma diferença de `~ 7,37%`. O Windows, por razões históricas, ainda utiliza os prefixos decimais para denotar capacidades em binário. Caso o leitor queira reproduzir os testes por conta própria, deve atentar-se a esse detalhe.

[[https://github.com/1mrschneider/project06_so/blob/main/Assets/Miscel%C3%A2nea/512%20GB%20SSD%20-%20Windows.png|alttext = Windows usando unidade incorreta]]

Assim sendo, os arquivos usados para os testes são:

| Arquivo        | Bytes | Tamanho (prefixo decimal) | Tamanho (prefixo binário) |
|----------------|-----------------|---------------|-------------------|
| arquivo1MB     | 1.000.000       | 1 MB          | 976,562 KiB       |
| arquivo10MB    | 10.000.000      | 10 MB         | 9,536 MiB         |
| arquivo50MB    | 50.000.000      | 50 MB         | 47,683 MiB        |
| arquivo100MB   | 100.000.000     | 100 MB        | 95,367 MiB        |
| arquivo1000MB  | 1.000.000.000   | 1 GB          | 953,674 MiB       |
| arquivo5000MB  | 5.000.000.000   | 5 GB          | 4,656 GiB         |
| arquivo10000MB | 10.000.000.000  | 10 GB         | 9,313 GiB         |

### Conexão Wi-Fi 2.4GHz

### Conexão Wi-Fi 5GHz

### Conexão cabeada GbE (10/100/1000)


