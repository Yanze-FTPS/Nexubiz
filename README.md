# Dompdf – Generación de reportes PDF en NEXUBIZ

## 1. Descripción

Dompdf es una biblioteca desarrollada en PHP que permite convertir contenido HTML en documentos PDF. Utiliza HTML y CSS para organizar y presentar la información.

En el proyecto **NEXUBIZ**, Dompdf se utilizará para crear reportes administrativos que puedan visualizarse, descargarse e imprimirse en formato PDF.

## 2. Objetivo dentro de NEXUBIZ

Facilitar la generación de documentos PDF con información almacenada en la base de datos del sistema.

Los reportes previstos son:

- Reporte de usuarios registrados.
- Reporte de emprendimientos.
- Reporte de ventas y pedidos.
- Reporte de productos e inventario.
- Reporte general del sistema.

## 3. Características principales

- Convierte contenido HTML en archivos PDF.
- Permite aplicar estilos CSS.
- Soporta tablas y diferentes estructuras HTML.
- Permite configurar el tamaño y la orientación de las páginas.
- Puede incluir imágenes compatibles.
- Permite mostrar el PDF en el navegador o descargarlo.

## 4. Requisitos

- PHP 7.1 o superior, según la versión utilizada.
- Extensión DOM de PHP.
- Extensión MBString de PHP.
- Dependencias incluidas en el paquete de distribución.

Se recomienda verificar los requisitos de la versión descargada en la documentación oficial.

## 5. Instalación manual

Para este proyecto se contempla la instalación manual, ya que el entorno de desarrollo no tiene Composer configurado.

1. Descargar el paquete de distribución de Dompdf.
2. Extraer el archivo ZIP dentro del proyecto.
3. Comprobar que incluya el archivo `autoload.inc.php`.
4. Cargar ese archivo desde PHP utilizando la ruta correspondiente.

**Importante:** los archivos identificados como `Source code` en GitHub no incluyen necesariamente todas las dependencias.

## 6. Ejemplo básico de uso

La ruta de `autoload.inc.php` debe ajustarse a la ubicación real de la biblioteca.

```php
<?php

require_once __DIR__ . '/dompdf/autoload.inc.php';

use Dompdf\Dompdf;

$dompdf = new Dompdf();

$html = '
    <h1>Reporte NEXUBIZ</h1>
    <p>Documento generado desde el sistema.</p>
';

$dompdf->loadHtml($html);
$dompdf->setPaper('A4', 'portrait');
$dompdf->render();

$dompdf->stream('reporte_nexubiz.pdf');

?>
```

## 7. Proceso de generación de reportes

1. El administrador selecciona el tipo de reporte.
2. El sistema consulta la información en la base de datos.
3. PHP organiza los resultados en HTML.
4. Dompdf convierte el contenido HTML en PDF.
5. El sistema muestra o descarga el documento.

## 8. Documentación oficial

- Repositorio: https://github.com/dompdf/dompdf
- README oficial: https://github.com/dompdf/dompdf/blob/master/README.md
- Versiones disponibles: https://github.com/dompdf/dompdf/releases

## 9. Licencia

Dompdf se distribuye bajo la licencia LGPL-2.1. Consulta el repositorio oficial para conocer las condiciones de uso y distribución.

---

**Proyecto:** NEXUBIZ  
**Componente:** Generación de reportes PDF  
**Tecnología:** PHP – Dompdf