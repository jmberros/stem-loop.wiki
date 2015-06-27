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
es conveniente copiarlos a un nuevo directorio junto con los FASTAs que se quieren
usar para la búsqueda.

## Realizar la búsqueda con los modelos descargados

A partir de aquí hay dos opciones:

### 1. Juntar todos los modelos en una database y correr `cmscan` (un solo trabajo largo)
```bash
cmpress.py [-o minifam.cm]
```
Este comando concatena todos los modelos del directorio en una base de datos y luego la indexa. El `-o all_models.cm` es opcional, sirve para elegir el nombre de la base de datos que se va a crear.

```bash
cmscan.py minifam.cm --fasta some_fasta.fa
```

### 2. Correr `cmsearch` para cada combinación de modelo/FASTA por separado (muchos trabajos cortos)

```bash
cmsearch.rb [--max]
```
El `--max` es opcional; hace una búsqueda extremadamente lenta, pero más exhaustiva.
