# Control de nivel

**Control de nivel** es un minijuego educativo de física desarrollado como parte del proyecto **EulerGames**. El juego simula una planta de control de nivel formada por un tanque cilíndrico con entrada de agua superior y salida por un orificio lateral bajo.

El objetivo del jugador es programar cómo se abrirá la válvula de entrada durante 100 segundos para que el nivel del agua alcance una altura requerida y se mantenga estable al final del proceso.

---

## Objetivo educativo

El juego está diseñado para introducir una idea básica de control de nivel en sistemas dinámicos.

A diferencia de una simulación pasiva, el estudiante debe:

1. leer los datos físicos del sistema;
2. diseñar un perfil de apertura de válvula;
3. ejecutar el programa;
4. observar la respuesta del tanque;
5. analizar si el nivel se estabilizó correctamente;
6. mejorar su estrategia en nuevos intentos.

El juego no calcula ni muestra un perfil óptimo antes del intento. La intención es que el estudiante aprenda mediante exploración, comparación y ajuste progresivo.

---

## Conceptos físicos involucrados

El juego trabaja principalmente con:

* continuidad de caudal;
* presión hidrostática;
* salida de agua por un orificio lateral;
* velocidad de salida tipo Torricelli;
* coeficiente de descarga;
* evolución temporal del nivel de agua;
* respuesta dinámica de un sistema;
* control de válvula en función del tiempo;
* estabilización alrededor de una altura objetivo.

El caudal de salida aumenta conforme sube el nivel del agua, ya que la presión sobre el orificio lateral se incrementa.

---

## Mecánica del juego

El sistema consiste en un tanque cilíndrico con dimensiones fijas, un orificio lateral bajo y un caudal máximo de entrada.

El jugador no elige un solo porcentaje de apertura, sino un **programa de apertura de válvula** durante 100 segundos.

El programa se define mediante un ecualizador de marcadores temporales:

* `0 s`
* `10 s`
* `20 s`
* `30 s`
* `40 s`
* `50 s`
* `60 s`
* `70 s`
* `80 s`
* `90 s`
* `100 s`

Entre marcadores, la apertura de la válvula se interpola linealmente.

El marcador de `0 s` está bloqueado en una apertura mínima de seguridad para representar un arranque gradual y evitar una apertura brusca inicial.

---

## Objetivo de la ronda

El objetivo es alcanzar una altura requerida del tanque y mantener el nivel estabilizado cerca de ella.

La simulación siempre corre hasta los 100 segundos. Al finalizar, el sistema evalúa si el nivel quedó estable dentro de la zona objetivo.

El juego registra el desempeño de cada intento para que el estudiante pueda mejorar su estrategia.

---

## Setpoint

La altura requerida puede elegirse de dos maneras:

* mediante un setpoint aleatorio;
* mediante un deslizador de altura personalizada.

No se permite ingresar datos manualmente para evitar valores no razonables y mantener la interacción visual.

---

## Controles

### Selección de marcador

El jugador puede seleccionar el marcador temporal que desea modificar de varias formas:

* click directo sobre el deslizador del ecualizador;
* click sobre los puntos de la curva de apertura;
* `Tab` para avanzar al siguiente marcador;
* `Shift + Tab` para regresar al marcador anterior;
* `←` y `→` para moverse entre marcadores.

### Ajuste de apertura

Una vez seleccionado un marcador:

* `↑` aumenta la apertura en 1%;
* `↓` disminuye la apertura en 1%;
* `Shift + ↑` aumenta la apertura en 0.1%;
* `Shift + ↓` disminuye la apertura en 0.1%.

También se incluyen botones para cambiar de marcador y modificar la apertura del deslizador activo.

---

## Visualización principal

La parte central del juego contiene tres gráficos principales.

### 1. Ecualizador de apertura

Muestra los marcadores temporales del programa de válvula. Cada deslizador representa el porcentaje de apertura en un instante específico.

El marcador activo se resalta visualmente.

### 2. Simulación del tanque

Muestra el tanque cilíndrico, el nivel de agua, el caudal de entrada, el orificio lateral y el chorro de salida.

El chorro lateral depende físicamente de la altura del agua sobre el orificio. La entrada de agua está visualmente conectada con el agua almacenada, y el ancho del flujo de entrada cambia según el porcentaje de apertura de la válvula.

### 3. Respuesta del sistema

Muestra la evolución del nivel del agua y la apertura de la válvula a lo largo del tiempo.

Incluye:

* curva de nivel del agua;
* línea de setpoint;
* curva de apertura de válvula;
* eje porcentual derecho;
* barra vertical que avanza con el tiempo;
* interacción con los puntos de apertura.

Este gráfico permite analizar cómo el programa de válvula afecta la respuesta del tanque.

---

## Evaluación de estabilización

La evaluación no se basa únicamente en tocar la altura objetivo.

Para considerar que el sistema se estabilizó, el juego analiza los valores finales del nivel del agua y revisa hacia atrás en el tiempo si el promedio se mantiene dentro de una tolerancia.

Esto evita que un intento se considere exitoso solo por cruzar momentáneamente el setpoint.

La intención es evaluar estabilización real, no solo llegada instantánea.

---

## Retroalimentación

Después de cada intento, el juego muestra:

* resultado de la ronda;
* altura final;
* error respecto al setpoint;
* tiempo de estabilización estimado;
* historial de intentos;
* mejor tiempo logrado para el setpoint actual.

El resultado se refuerza visualmente con:

* foco industrial verde si acierta;
* foco industrial rojo si falla;
* brillo general verdoso o rojizo en la interfaz.

---

## Historial de intentos

El jugador puede repetir el mismo setpoint varias veces.

El juego conserva un registro de intentos para que el estudiante compare sus estrategias y mejore gradualmente.

El botón **Volver a intentar** reinicia la simulación conservando:

* el mismo tanque;
* el mismo orificio;
* el mismo caudal máximo;
* el mismo setpoint.

---

## Características principales

* Juego ejecutable directamente en navegador.
* Desarrollado en un solo archivo `index.html`.
* Sin librerías externas.
* Simulación en tiempo físico real.
* Tanque, orificio y caudal máximo constantes.
* Setpoint aleatorio o personalizado.
* Control mediante ecualizador de válvula.
* Interpolación lineal entre marcadores.
* Simulación completa de 100 segundos.
* Chorro lateral físicamente coherente.
* Entrada de agua con grosor variable según apertura.
* Gráfica de respuesta del sistema.
* Eje porcentual derecho para la apertura.
* Barra vertical de avance temporal.
* Interacción entre ecualizador y gráfica porcentual.
* Historial de intentos.
* Foco industrial de acierto o fallo.
* Retroalimentación posterior al intento.

---

## Modelo físico simplificado

La altura del agua evoluciona según la diferencia entre el caudal de entrada y el caudal de salida.

El caudal de entrada depende del porcentaje de apertura programado por el usuario.

El caudal de salida depende del área del orificio, del coeficiente de descarga y de la altura de agua sobre el orificio.

Entre marcadores temporales, la apertura de la válvula se interpola linealmente.

---

## Filosofía EulerGames

Este juego forma parte de **EulerGames**, una colección de minijuegos educativos de física y matemáticas.

La filosofía del proyecto es que los juegos no sean simulaciones pasivas ni ejercicios resueltos automáticamente. El estudiante debe:

1. leer datos físicos;
2. calcular, razonar o diseñar una estrategia;
3. tomar una decisión;
4. probar su respuesta;
5. recibir retroalimentación física después del intento.

El juego busca funcionar como un reto interactivo, no como una calculadora disfrazada.

---

## Cómo usar

Solo es necesario abrir el archivo:

```text
index.html
```

en cualquier navegador moderno.

No requiere instalación, servidor local ni dependencias externas.

---

## Tecnologías utilizadas

* HTML
* CSS
* JavaScript
* Canvas API

---

## Estado del proyecto

Versión funcional del minijuego **Control de nivel**.

El juego ya incluye la mecánica principal, simulación física, controles, retroalimentación visual, gráfico de respuesta, interacción con el perfil de apertura e historial de intentos.
