# Sistema de parqueadero

Un generador de placas (C++) envía datos por socket a un visualizador (Python) que muestra las celdas del parqueadero. La comunicación del lado del visualizador pasa por una librería dinámica hecha en C++ y envuelta con SWIG.

## Arquitectura

<img width="1674" height="1285" alt="uml" src="https://github.com/user-attachments/assets/fdbb2576-df55-4e87-8e00-f71974d907d3" />


- **GeneradorPlacas / ClienteSocket:** crean y envían el mensaje.
- **Receptor:** clase principal de la librería; usa `ServidorSocket`, `Parqueadero` e `Historial`.
- **Parqueadero / Celda:** estado de las 20 celdas.
- **Interfaz:** ventana en Python que consulta a `Receptor` y dibuja las celdas.

## Protocolo

Mensaje: `PLACA;HORA;CELDA` → `ABC123;14:35:02;7`

| Respuesta | Significa |
|---|---|
| `OCUPADA;7;libres=19` | La celda 7 quedó ocupada |
| `LIBERADA;7;libres=20` | La placa se repitió y la celda se liberó |
| `ERROR;motivo` | Celda ocupada, fuera de rango o formato inválido |

## Uso

1. Compilar la librería: `swig -c++ -python parqueaderolib.i` y `python setup.py build_ext --inplace`.
2. Ejecutar `python main.py` en el equipo del visualizador (puerto 8080 abierto en el firewall).
3. Ejecutar `generador.exe` en el otro equipo, escribir la IP del primero y elegir 2 o 5 segundos.
