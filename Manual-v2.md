## Descargar los modelos de Rfam y calibrarlos

Comenzar a trabajar en un directorio nuevo:

```bash
mkdir new_project
cd new_project
```

Poner todos los accession-codes en un archivo de texto (un código por línea):

```bash
nano accession-codes

RF001999
RF001998
(...)
```

Guardar el archivo como `accession-codes`. A continuación, con el siguiente comando:

```bash
cat accession-codes | download-stockholms.rb | cmbuild.rb | cmcalibrate-enqueue.rb --cpu=1
```

1. se descargará el stockholm de Rfam correspondiente a cada código
2. se creará el modelo de covarianza para cada stockholm
3. se encolará el trabajo de calibración para cada modelo

En este punto hay que esperar a que el servidor termine de calibrar los modelos.
Dependiendo de la cantidad y complejidad de los modelos, esto puede tardar horas o días.
Una vez que todos los modelos ya estén calibrados (archivos terminados en `.c.cm`),
resta copiar en este directorio el o los FASTAs que se quieren usar para la búsqueda.

## Hacer una búsqueda usando los modelos descargados

Hay dos opciones para buscar utilizando los modelos, (1) usar `cmscan.py`, que crea un único trabajo largo que busca todos los modelos en todos los FASTA, o (2) usar `cmsearch.rb`, que crea trabajos separados por cada combinación modelo/FASTA.

### 1. Juntar todos los modelos en una database y correr `cmscan` (un solo trabajo largo)
```bash
cmpress.py -o minifam.cm
```
Este comando concatena todos los modelos del directorio en un archivo único (con nombre `minifam.cm` en el ejemplo) y luego indexa esa 'base de datos' con `cmpress`. El resultado son varios archivos del mismo nombre y distinta extensión, creados por INFERNAL.

```bash
cmscan-enqueue.py minifam.cm --fasta ANT01-metagenome.fna
```
Este comando encola un único trabajo de búsqueda de todos los modelos reunidos en `minifam.cm` en el FASTA `ANT01-metagenome.fna`. Los resultados se vuelcan en dos archivos, uno con el output completo, otro con la tabla resumida. En este caso serán: `minifam__in__ANT01-metagnome.cmscan-output y minifam__in__ANT01-metagnome.cmscan-tbl`.

### 2. Correr `cmsearch` para cada combinación de modelo/FASTA por separado (muchos trabajos cortos)

Como opción alternativa al `cmscan`, una vez reunidos los modelos calibrados y los FASTA en un mismo directorio, se puede correr el siguiente comando:

```bash
cmsearch.rb [--max]
```
Este comando busca cada modelo `*.c.cm` en cada FASTA presente en el directorio, usando `cmsearch`.
Se crean dos archivos de resultados por cada combinación modelo/FASTA: uno con el output completo, otro con la tabla resumida. El `--max` es opcional; hace una búsqueda extremadamente lenta, pero más exhaustiva.

## Crear un .csv con los resultados

Sea cual fuere el comando utilizado (`cmscan.py` o `cmsearch.rb`), los resultados se vuelcan en archivos `.cmscan-tbl` o `.cmsearch-tbl` que pueden transformarse en CSVs eligiendo uno de los siguientes comandos:

* Para tomar sólo los **hits sobre el umbral de inclusión** (`!`):
```bash
cat *tbl | grep ! | awk '{ s=""; for (i=1; i<=17; i++) s=s $i ","; print s }' > all-results-over-threshold.csv
```

* Para tomar **todos los hits** (`!` o `?`):
```bash
cat *tbl | grep '!\|?' | awk '{ s=""; for (i=1; i<=17; i++) s=s $i ","; print s }' > all-results.csv
```

Los archivos de resultados (`all-results-over-threshold.csv` o `all-results.csv`) pueden abrirse con Excel.