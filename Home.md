Welcome to the SISTEMA-DE-PARQUEADERO wiki!
Arquitectura
![Diagrama UML](uml.png)
Componentes
Componente	Lenguaje	Responsabilidad
`generador/`	C++	Crea mensajes `PLACA;HORA;CELDA` y los envía por TCP (`GeneradorPlacas`, `ClienteSocket`).
`libreria/`	C++ + SWIG	Librería dinámica `parqueaderolib`: servidor TCP, estado de las celdas e historial (`Receptor`, `ServidorSocket`, `Parqueadero`, `Celda`, `Historial`).
`visualizador/`	Python	Carga la librería y dibuja la cuadrícula de celdas (`Interfaz`, `main.py`).
Flujo
El generador crea un mensaje: placa nueva en una celda libre, o una placa ya adentro (salida).
`ClienteSocket` lo envía al puerto 8080.
La clase `Receptor` (en la librería) lo recibe con `ServidorSocket`, se lo pasa a `Parqueadero` y guarda el evento en `Historial`.
`Interfaz` pregunta a `Receptor.atender()` cada 50 ms y redibuja las celdas.
¿Por qué una librería dinámica?
El código de sockets y la lógica del parqueadero están en C++. SWIG genera el puente (`_parqueaderolib.pyd`, una DLL) y Python lo usa con `import parqueaderolib`, sin reescribir nada.