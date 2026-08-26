# kronus-dump

Clientes de dump (`mysqldump`, `mariadb-dump`, `pg_dump`) que o **Kronus
Backup** baixa quando precisa deles.

Este repositório não tem código. Ele é uma **prateleira**: o
[`manifesto.json`](manifesto.json) diz o que existe, e os arquivos ficam
anexados aos *releases*.

---

## Por que isto existe

A máquina que roda o agente quase nunca é a máquina do banco. Um servidor
de arquivos que faz backup de um MySQL na rede não tem motivo para ter o
MySQL instalado — e não tem. Antes, o backup falhava pedindo que se
instalasse um servidor de banco inteiro numa máquina que só queria um
executável de 3 MB.

Há outras duas formas de isso dar errado, e as duas são silenciosas:

- **Cliente mais antigo que o servidor.** Ele copia sem os pedaços que não
  entende. O dump sai, o backup é dado como concluído, e a falta só
  aparece na restauração.
- **Cliente do programa errado.** O `mysqldump` do MySQL contra um
  servidor MariaDB gera um dump que não recarrega limpo. Os dois
  divergiram; o nome parecido é herança.

Por isso o agente identifica o servidor antes (MySQL e MariaDB anunciam
programa e versão no primeiro pacote da conexão, antes de qualquer
autenticação) e escolhe — ou baixa — o cliente certo para ele.

## O que o agente faz com isto

1. Descobre com quem vai falar: `MariaDB 10.11.6`, por exemplo.
2. Procura um cliente compatível **já instalado** na máquina.
3. Não achando, lê o `manifesto.json` daqui e baixa o que serve.
4. **Confere o SHA-256 antes de descompactar.**
5. Guarda em `C:\ProgramData\Kronus\Agent\db\<programa>-<versão>-<arq>\`.

O download acontece no **teste de conexão**, quando a pessoa está na
frente da tela — nunca na janela do backup, para não somar uma dependência
de rede ao momento mais crítico.

## A regra de compatibilidade

Ela mora no agente, e não neste manifesto, porque é regra e não dado:

- **mesmo programa** — MySQL não substitui MariaDB, nem o contrário;
- **cliente igual ou mais novo que o servidor**;
- entre os que servem, o **mais antigo** — quanto maior a distância entre
  cliente e servidor, maior a chance de o dump usar sintaxe que aquele
  servidor não conhece na restauração;
- **PostgreSQL: sempre o mais novo.** É o que a documentação dele manda; o
  `pg_dump` novo atende servidores antigos.

A consequência prática para quem mantém este repositório: **publicar a
versão mais nova de cada linha cobre as anteriores**. Não é preciso um
pacote por versão de servidor.

## O manifesto

```json
{
  "versao_do_manifesto": 1,
  "clientes": [
    {
      "programa": "mysql",
      "versao": "8.4.10",
      "arquitetura": "x64",
      "sistema": "windows",
      "arquivo": "mysql-8.4.10-windows-x64.zip",
      "url": "https://github.com/Shark-TI/kronus-dump/releases/download/v1/mysql-8.4.10-windows-x64.zip",
      "sha256": "…",
      "tamanho_bytes": 11243863,
      "executaveis": {
        "dump": "bin/mysqldump.exe",
        "cliente": "bin/mysql.exe"
      }
    }
  ]
}
```

**`versao_do_manifesto`** existe para um agente antigo **recusar** um
formato que ele não entende, em vez de interpretar campos errados em
silêncio.

**`executaveis`** diz onde os programas estão dentro do zip. O layout
varia por fornecedor, e adivinhar caminho dentro de arquivo compactado é
como isto passa a falhar quando alguém muda a árvore dele.

**`cliente`** não é acessório: é ele que roda o `SHOW DATABASES` quando o
backup usa "Todos os bancos". Um pacote só com o executável de dump faz
esse caso falhar justamente na máquina sem banco instalado.

## Por que os arquivos ficam nos *releases*, e não no repositório

Zips já estão comprimidos: o git não os comprime, guarda cada versão
inteira e para sempre. Com quatro programas e várias versões, o clone
viraria gigabytes em poucos meses — e todo mundo que clonasse pagaria por
binários que talvez nunca use.

Anexo de release não conta para o tamanho do repositório e aceita até
2 GB por arquivo. Aqui ficam só o manifesto e este texto.

## Como publicar uma versão nova

Os pacotes são montados e conferidos no repositório do produto, em
`db-clients/`, que tem os scripts e as instruções:

```powershell
powershell -File db-clients\montar-pacotes.ps1     # monta a partir dos originais
powershell -File db-clients\novo-pacote.ps1 -Zip … # calcula SHA-256 e grava no manifesto
powershell -File db-clients\validar.ps1            # confere tudo antes de subir
powershell -File db-clients\validar.ps1 -Remoto    # confere o que o GitHub está servindo
```

O último passo não é excesso de zelo: entre o zip da sua pasta e o zip que
o GitHub serve há um upload, e é exatamente ali que um arquivo trocado
passa despercebido.

## Origem dos binários

Todos vêm do site oficial de cada fornecedor, do pacote **ZIP** (nunca do
instalador):

| Programa | Origem |
|---|---|
| MySQL | dev.mysql.com/downloads/mysql/ |
| MariaDB | mariadb.org/download/ |
| PostgreSQL | enterprisedb.com/download-postgresql-binaries |

De cada um se extrai apenas o executável de dump, o cliente de linha de
comando e as DLLs de que eles dependem.
