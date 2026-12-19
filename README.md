# Producto multiplicador por lotes

Aplicación web estática para preparar fotos de productos directamente en el navegador. No utiliza servidor ni sube las imágenes.

## Funciones

- Carga por lote de fotos JPG, PNG y WebP.
- Eliminación local del fondo blanco conectado a los bordes, con tolerancia ajustable.
- Variantes asignadas por producto: cada foto empieza en x2 y admite cantidades adicionales independientes de hasta 36 unidades.
- Selección individual o masiva de fotos para añadir una misma variante, por ejemplo x15 a dos productos seleccionados.
- Diseños de cuadrícula, pirámide apilada y mosaico escalonado.
- Ajustes de margen, separación, tamaño de las unidades y dimensiones del lienzo cuadrado.
- Descarga de todas las composiciones en JPG dentro de un ZIP.

## Uso local

Abre `index.html` en un navegador moderno y selecciona las imágenes. Cada foto empieza con x2; marca una o varias filas, escribe la cantidad que quieras y pulsa **Añadir variante** para asignarla solo a esas fotos. Elige el diseño y pulsa **Procesar lote**. El ZIP se descargará al terminar.

## Publicar en GitHub Pages

1. Sube `index.html` y `README.md` a la raíz de la rama `main`.
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`, y guarda.
4. Abre la URL que GitHub Pages muestre en esa sección.

El sitio no requiere pasos de compilación ni dependencias externas. Las imágenes se procesan con Canvas en el dispositivo del usuario.

## Nota sobre el recorte

El fondo se quita mediante un recorte por color conectado a los bordes, no mediante IA. Los productos con partes blancas que toquen el fondo pueden requerir ajustar la tolerancia.
