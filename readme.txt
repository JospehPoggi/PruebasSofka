# Instrucciones de Uso

## Requisitos Previos

* Tener instalado Apache JMeter.
* Verificar que el archivo `Data.csv` se encuentre íntegro y disponible.

## Ejecución de la Prueba

Paso 1

Abrir JMeter y cargar el archivo de pruebas `PruebaSofka.jmx`.

Paso 2

Dentro del elemento `Configuración CSV` (`CSV Data Set Config`), verificar que la ruta configurada corresponda al archivo `Data.csv` incluido junto con el script de pruebas.

Paso 3

Ejecutar el plan de pruebas desde JMeter.

Paso 4

Una vez iniciada la ejecución, se generará automáticamente una carpeta denominada `Reportes` dentro de la carpeta `bin` de la instalación de JMeter.

Paso 5

Dentro de la carpeta `Reportes` se encontrará el archivo `Resultados.csv`, el cual contiene el detalle de los resultados obtenidos durante la ejecución. Los resultados también podrán visualizarse directamente desde JMeter mediante el listener `Informe Agregado` (`Aggregate Report`).
