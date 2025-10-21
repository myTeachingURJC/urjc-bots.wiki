

## Listado de estudiantes

Dentro de la [Intranet URJC](https://www.urjc.es/intranet-urjc) hay que acceder al [portal de servicios](https://gestion.urjc.es/ServiciosApp/). Ingresamos con nuestras credenciales. Ahí tenemos la opción de **Docencia/Listas de estudiantes**. En la parte superior tenemos un enlace para exportar a hoja de cálculo (excel). Se baja el fichero **report.xls**

* Ejecutamos el script `convert_ods.sh`:

```bash
obijuan@corellia:~/Develop/myTeachingURJC/urjc-bots$ bash convert_ods.sh 
convert /home/obijuan/Develop/myTeachingURJC/urjc-bots/report.xls -> 
/home/obijuan/Develop/myTeachingURJC/urjc-bots/report.ods 
using filter : calc8
FICHERO GENERADO: listado_orig.ods
```

Se genera el fichero **listado_orig.ods**, que está en el formato de **libreoffice**

* Ejecutamos el script `list_gen.py`:

```
obijuan@corellia:~/Develop/myTeachingURJC/urjc-bots$ ./list_gen.py 
1 1 yyyyyyyyy xxxxxxxxxxxxxx, xxxxxxxxx 
2 3 yyyyyyyyy xxxxxxxxxxxxxx, xxxxxxxxx
1 1 yyyyyyyyy xxxxxxxxxxxxxx, xxxxxxxxx
[...]
1 1 yyyyyyyyy xxxxxxxxxxxxxx, xxxxxxxxx
Estudiantes Totales: 40

Fichero de salida: listado-1.ods
```
Esto genera la hoja de calculo para libreoffice que contiene un estudiante por fila y con sólo la información que nos interesa (el resto se descarta). El fichero obtenido es **listado-1.ods**

Este es ya el fichero que procesamos manualmente para añadir los apartados de las notas

## Estilo tablas

El estilo usado por defecto en las tablas es: **Simple Grid Rows**
Sólo hay que **seleccionar** la tabla completa e ir a la opción **Format/Autoformat styles**

## Chuleta de acciones comunes

* **Ajuste óptimo de la anchura columnas**: Seleccionar la columna. Botón derecho. Optimal Width

## Descarga del listado de estudiantes desde Aula Virtual


