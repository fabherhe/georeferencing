# Georreferenciación de Transformadores - Afinia

## Descripción

Este proyecto es una demostración práctica de georreferenciación aplicada a la gestión de activos en el sector energético de Colombia. Específicamente, se enfoca en la visualización geoespacial de los transformadores pertenecientes a la empresa Afinia, una compañía líder en distribución de energía eléctrica en el país.

A través de técnicas de análisis de datos y mapas interactivos, este notebook Jupyter presenta dos visualizaciones principales:
- **Mapa de calor**: Muestra la densidad de transformadores en diferentes zonas, ayudando a identificar áreas con mayor concentración de activos críticos.
- **Mapa con puntos de ubicación**: Proporciona una vista detallada de cada transformador con marcadores agrupados, facilitando la localización precisa y el acceso a información específica de cada unidad.

Este proyecto no solo ilustra el poder de la georreferenciación para la localización de activos, sino que también resalta su importancia en la planificación estratégica, el mantenimiento preventivo y la optimización de la red eléctrica. Al convertir datos crudos en insights visuales, contribuimos a una gestión más eficiente y sostenible de la infraestructura energética.

## Características

- **Extracción de datos**: Conexión segura a base de datos Oracle para obtener coordenadas y metadatos de transformadores.
- **Limpieza de datos**: Filtrado automático de registros con coordenadas inválidas o faltantes.
- **Visualizaciones interactivas**: 
  - Mapa de calor dinámico con Folium.
  - Mapa de puntos con clustering para manejar grandes volúmenes de datos.
- **Exportación de datos**: Generación de archivos CSV para análisis adicionales.
- **Código reproducible**: Notebook completamente documentado y ejecutable.

## Tecnologías Utilizadas

- **Python**: Lenguaje principal para el análisis de datos.
- **Pandas**: Manipulación y limpieza de datos.
- **SQLAlchemy**: Interfaz para conexión a base de datos Oracle.
- **Folium**: Creación de mapas interactivos basados en Leaflet.
- **Jupyter Notebook**: Entorno para desarrollo y presentación del análisis.

## Requisitos

- Python 3.7+
- Acceso a base de datos Oracle (requiere credenciales y driver cx_Oracle)
- Bibliotecas: pandas, sqlalchemy, cx_Oracle, folium

## Instalación

1. Clona este repositorio:
   ```bash
   git clone https://github.com/fabherhe/georeferencing.git
   cd georreferenciacion-transformadores-afinia
   ```

2. Instala las dependencias:
   ```bash
   pip install pandas sqlalchemy cx_Oracle folium
   ```

3. Instala el driver Oracle (cx_Oracle requiere Oracle Instant Client).

## Uso

1. Abre el notebook `description_transformadores.ipynb` en Jupyter Notebook o JupyterLab.
2. Configura tus credenciales de la base de datos en la celda correspondiente.
3. Edita la query para que se ajuste al esquema de tu base de datos, clave los campos longitud y latitud.
4. Ejecuta las celdas secuencialmente para:
   - Conectar a la base de datos.
   - Extraer y limpiar los datos.
   - Generar los mapas interactivos.

Los mapas se renderizarán directamente en el notebook, permitiendo interacción como zoom, pan y clic en marcadores para obtener información detallada.

## Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar este proyecto:

1. Fork el repositorio.
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`).
3. Commit tus cambios (`git commit -am 'Añade nueva funcionalidad'`).
4. Push a la rama (`git push origin feature/nueva-funcionalidad`).
5. Abre un Pull Request.


## Contacto

Para preguntas o colaboraciones, puedes contactarme a través de GitHub o LinkedIn.

---

*Este proyecto forma parte de mi portafolio profesional, demostrando habilidades en análisis de datos geoespaciales, visualización y gestión de bases de datos en el contexto del sector energético colombiano.*