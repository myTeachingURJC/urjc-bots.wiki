

## Listado de estudiantes

Dentro de la [Intranet URJC](https://www.urjc.es/intranet-urjc) hay que acceder al [portal de servicios](https://gestion.urjc.es/ServiciosApp/). Ingresamos con nuestras credenciales. Ahí tenemos la opción de **Docencia/Listas de estudiantes**. En la parte superior tenemos un enlace para exportar a hoja de cálculo (excel). Se baja el fichero **report.xls**

* Ejecutamos el script `convert_ods.sh`:

```
obijuan@corellia:~/Develop/myTeachingURJC/urjc-bots$ bash convert_ods.sh 
convert /home/obijuan/Develop/myTeachingURJC/urjc-bots/report.xls -> 
/home/obijuan/Develop/myTeachingURJC/urjc-bots/report.ods 
using filter : calc8
FICHERO GENERADO: listado_orig.ods
```

Se genera el fichero **listado_orig.ods**, que está en el formato de **libreoffice**


