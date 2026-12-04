<div align="center">
  <h1>🧬 Segmentación Multidimensional del Riesgo Materno-Neonatal en Ecuador (2025)</h1>
  <p><strong>Análisis exploratorio y segmentación no supervisada</strong> de registros de nacidos vivos y defunciones fetales del Ecuador.</p>
  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
    <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
    <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab">
  </p>
</div><hr><h2>📊 Vista previa</h2><p align="center">
  <!-- Cuando agregues tus capturas, quita los comentarios y conserva los nombres de archivo. -->
  <!-- <img src="images/vulnerabilidad_provincial.png" alt="Mapa de vulnerabilidad materno-neonatal por provincia" width="90%"> -->
  <em>Mapa de vulnerabilidad materno-neonatal por provincia</em>
</p>
<p align="center">
  <!-- <img src="images/perfiles_kmeans.png" alt="Perfiles identificados mediante K-Means" width="90%"> -->
  <em>Perfiles identificados mediante segmentación K-Means</em>
</p><hr><h2>🎯 Objetivo y preguntas de análisis</h2><p>El proyecto busca identificar patrones maternos, neonatales y territoriales que permitan describir distintos perfiles de vulnerabilidad en los registros estadísticos de Ecuador correspondientes a 2025.</p><ol>
  <li>¿Qué perfiles perinatales se identifican entre los nacidos vivos?</li>
  <li>¿Qué características diferencian los registros de defunciones fetales?</li>
  <li>¿Cómo se agrupan las provincias según sus indicadores de atención obstétrica y prematuridad?</li>
  <li>¿Qué perfiles aparecen al relacionar edad materna, nivel educativo y controles prenatales?</li>
</ol><hr><h2>🔎 Hallazgos principales</h2><table>
  <thead>
    <tr>
      <th align="left">👶 Nacidos vivos</th>
      <th align="left">🕊️ Defunciones fetales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">Se identificaron tres perfiles. El grupo de mayor vulnerabilidad representa el <strong>7,17 % (14.606 registros)</strong>, con promedios de <strong>34,06 semanas de gestación</strong> y <strong>2.036 g</strong> de peso al nacer.</td>
      <td valign="top">Se identificaron tres perfiles diferenciados. Uno presenta un promedio de <strong>24,85 semanas de gestación</strong> y <strong>798 g</strong> de peso; otro registra una edad materna promedio de <strong>35,02 años</strong>.</td>
    </tr>
    <tr>
      <th align="left">🗺️ Perfiles territoriales</th>
      <th align="left">📚 Perfil socioeducativo</th>
    </tr>
    <tr>
      <td valign="top">Un perfil provincial registra una proporción promedio de cesáreas de <strong>59,86 %</strong>. Otro presenta la mayor proporción de prematuridad, con <strong>11,15 %</strong>.</td>
      <td valign="top">El grupo más numeroso representa el <strong>54,65 %</strong> de los registros. Su edad materna promedio es de <strong>23,79 años</strong> y registra <strong>5,75 controles prenatales</strong> en promedio.</td>
    </tr>
  </tbody>
</table><hr><h2>🛠️ Proceso de trabajo</h2><ol>
  <li><strong>Carga de datos:</strong> lectura de los registros estadísticos de nacidos vivos y defunciones fetales.</li>
  <li><strong>Limpieza y preparación:</strong> revisión de tipos de datos, categorías, valores faltantes y variables relevantes.</li>
  <li><strong>Transformación:</strong> preparación de variables para el análisis descriptivo y los modelos de segmentación.</li>
  <li><strong>Análisis exploratorio (EDA):</strong> estudio de indicadores maternos, neonatales, socioeducativos y territoriales mediante tablas y visualizaciones.</li>
  <li><strong>Estandarización:</strong> escalado de variables numéricas con <code>StandardScaler</code> antes del modelado.</li>
  <li><strong>Segmentación:</strong> aplicación de K-Means con tres grupos para explorar perfiles dentro de cada análisis.</li>
  <li><strong>Interpretación:</strong> comparación de centroides y tamaños de los clústeres para describir sus características predominantes.</li>
</ol><hr><h2>🧰 Herramientas y tecnologías</h2><p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab">
</p><hr><h2>▶️ Cómo ejecutar el proyecto</h2><ol>
  <li>Abre el notebook en <a href="https://colab.research.google.com/">Google Colab</a>.</li>
  <li>Descarga los archivos originales de datos desde el portal oficial del INEC.</li>
  <li>Carga los archivos requeridos en el entorno de Colab, respetando los nombres y rutas definidos en el notebook.</li>
  <li>Ejecuta las celdas en orden para reproducir la preparación de datos, el análisis exploratorio y los modelos K-Means.</li>
</ol><hr><h2>📂 Datos</h2><p>Los datos corresponden a las estadísticas de <strong>nacidos vivos</strong> y <strong>defunciones fetales</strong> del INEC para 2025. Los archivos originales no se incluyen en este repositorio.</p><blockquote>
  <strong>Nota:</strong> antes de ejecutar el notebook, verifica los nombres exactos de los archivos CSV y las rutas de carga indicadas en las primeras celdas.
</blockquote><h3>📁 Estructura del repositorio</h3><pre>
.
├── Segmentacion_Riesgo_Materno_Neonatal.ipynb
├── images/
│   ├── vulnerabilidad_provincial.png
│   └── perfiles_kmeans.png
├── README.md
└── LICENSE
</pre><hr><h2>⚠️ Limitaciones y próximos pasos</h2><ul>
  <li><strong>Los clústeres son perfiles estadísticos</strong>, no diagnósticos médicos ni predicciones individuales de complicaciones.</li>
  <li>Las diferencias observadas entre provincias o grupos poblacionales no demuestran relaciones causales.</li>
  <li>Los resultados dependen de las variables seleccionadas, la calidad de los registros y el tratamiento de los valores faltantes.</li>
  <li>Una proporción elevada de cesáreas no demuestra por sí sola que existan intervenciones innecesarias; se requiere contexto clínico y obstétrico.</li>
  <li><strong>Próximo paso:</strong> evaluar la estabilidad de los perfiles con otras configuraciones y métodos de clustering, e incorporar variables adicionales cuando estén disponibles.</li>
</ul><hr><h2>📄 Licencia</h2><p>© 2026 Isaías Cabanilla. Todos los derechos reservados. El código se publica únicamente para visualización y evaluación.</p>
<p>Los datos pertenecen a sus fuentes originales (INEC) y no se incluyen en este repositorio.</p><hr><h2>👤 Autor</h2><p><strong>Isaías Cabanilla</strong> · <a href="https://www.linkedin.com/in/isaias-cabanilla/">LinkedIn</a> · <a href="https://github.com/IsaCab7000">GitHub</a></p>
