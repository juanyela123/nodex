<p align="center">
  <img src="logo-icon.svg" alt="Logo de NODEX" width="120">
</p>


<h1 align="center">NODEX</h1>

<p align="center">
  <strong>Structural Analysis Studio</strong><br>
  Análisis de cerchas planas con el método matricial de rigidez directa, desde el navegador.
</p>

NODEX es un proyecto independiente de ingeniería civil para modelar, analizar y documentar cerchas 2D. Es una herramienta **académica y experimental**, contenida en un solo archivo HTML, sin instalación ni conexión a Internet.

## Características

- **Modelado gráfico** de nodos y barras, con coordenadas exactas o longitud y ángulo.
- **Edición avanzada:** selección múltiple, trasladar, duplicar, reflejar, deshacer y rehacer.
- **Materiales** predefinidos (acero, aluminio, hormigón, madera, titanio) o personalizados.
- **Casos de carga** independientes sobre la misma geometría y apoyos.
- **Resultados:** desplazamientos, reacciones, fuerzas axiales, tensiones, deformaciones y deformada amplificada.
- **Inspección de matrices** de rigidez y vectores del sistema.
- **Memoria de cálculo** en HTML o PDF.
- **Laboratorio de validación** con diez casos de referencia.
- Tema claro y oscuro.

## Cómo usarlo

1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno.
3. Carga un ejemplo o crea tu propio modelo:
   - Crea los nodos (`N`) y únelos con barras (`B`).
   - Selecciona (`V`) los nodos para definir apoyos y cargas, y pulsa **Aplicar cambios**.
   - Selecciona las barras para editar `E` y `A`.
4. Pulsa **Analizar** y revisa los resultados.

Los modelos no se guardan automáticamente: descarga el archivo JSON para conservar tu trabajo.

## Atajos de teclado

| Tecla | Acción |
|---|---|
| `V` | Seleccionar |
| `N` | Crear nodo |
| `B` | Crear barra |
| `D` | Eliminar |
| `H` | Mover el plano |
| `F` | Ajustar vista |
| `Supr` | Eliminar selección |
| `Ctrl` + `Z` / `Ctrl` + `Y` | Deshacer / Rehacer |
| `Esc` | Cancelar |
| `Mayús` + clic o arrastre | Selección múltiple |

## Convenciones y unidades

Eje +X hacia la derecha, +Y hacia arriba y ángulos antihorarios desde +X.

| Magnitud | Unidad |
|---|---|
| Longitud | m |
| Carga y fuerza axial | kN |
| Módulo de elasticidad (E) | GPa |
| Área (A) | cm² |
| Desplazamiento | mm |
| Tensión | MPa |
| Deformación | µε |

En el gráfico, **rojo** indica tracción, **azul** compresión y **gris** fuerza nula.

## Metodología

1. Ensamblaje de la matriz de rigidez global **K**.
2. Reducción del sistema según las restricciones.
3. Solución de **K<sub>ff</sub> U<sub>f</sub> = F<sub>f</sub>** por eliminación gaussiana con pivoteo parcial y escalado diagonal.
4. Cálculo de reacciones (**R = KU − F**), fuerzas axiales (**N = EA/L · g·U<sub>e</sub>**) y tensiones (**σ = N/A**).

## Formatos de archivo

| Contenido | Formato |
|---|---|
| Modelo (guardar y abrir) | JSON |
| Resultados y matrices | CSV |
| Vista del modelo | SVG, PNG |
| Memoria de cálculo | HTML, PDF |
| Resultados de validación | JSON |

## Estructura del repositorio

```
├── examples/     # Ejemplos
├── validation/   # Material de validación
├── index.html    # Aplicación completa
├── logo.svg      # Logo
└── LICENSE       # Licencia MIT
```

## Alcance y limitaciones

NODEX considera cerchas 2D articuladas, elasticidad lineal, pequeñas deformaciones y cargas nodales. **No** considera flexión, pandeo, plasticidad, cargas distribuidas, combinaciones normativas ni diseño constructivo. El editor admite hasta 300 nodos y 1.000 barras.

> [!WARNING]
> El equilibrio y las pruebas de validación no certifican la seguridad de una estructura. Cualquier aplicación real requiere verificación independiente por un profesional.

## Autor

**Juan Diego Yela Salazar**

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).
