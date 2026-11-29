# Sistema Integral de Gestión - Software FJ

## Descripción del proyecto

Sistema de gestión de clientes, servicios y reservas desarrollado en Python utilizando programación orientada a objetos.

El proyecto permite registrar clientes, administrar servicios especializados, crear reservas, calcular costos y controlar errores mediante excepciones personalizadas.

## Tecnologías utilizadas

- Python 3.13.16
- Programación orientada a objetos
- Manejo de excepciones
- Registro de eventos mediante archivos de texto

## Estructura del proyecto

- `main.py`: ejecuta las 26 operaciones de demostración.
- `entidades.py`: contiene la clase abstracta Entidad y la clase Cliente.
- `servicios.py`: define la clase abstracta Servicio y los tres servicios especializados.
- `reservas.py`: administra la creación, confirmación, cancelación y procesamiento de reservas.
- `gestor.py`: gestiona clientes, servicios y reservas mediante listas internas.
- `excepciones.py`: contiene las excepciones personalizadas.
- `registro.py`: configura el registro de eventos y errores.
- `pruebas.py`: contiene pruebas automatizadas utilizando unittest.
- `eventos.log`: almacena los eventos y errores generados durante la ejecución.
- `salida_prueba.txt`: contiene una salida de ejemplo del programa.

## Servicios implementados

1. Reserva de salas.
2. Alquiler de equipos.
3. Asesoría especializada.

## Funcionalidades

- Registro y validación de clientes.
- Creación y administración de servicios.
- Gestión de reservas.
- Confirmación y cancelación de reservas.
- Cálculo de costos con impuestos y descuentos.
- Aplicación de herencia y polimorfismo.
- Manejo de excepciones personalizadas.
- Encadenamiento de excepciones.
- Registro de eventos y errores.
- Ejecución de 26 operaciones de demostración.

## Ejecución y pruebas

Se requiere Python 3.13.16 o una versión compatible.

Para ejecutar la demostración, abrir una terminal dentro de la carpeta del proyecto y ejecutar:

```powershell
py main.py
```

Para ejecutar las pruebas automatizadas:

```powershell
py -m unittest pruebas -v
```

## Manejo de excepciones

El sistema implementa estructuras `try`, `except`, `else` y `finally` para controlar errores y permitir que la aplicación continúe funcionando.

También utiliza excepciones personalizadas y encadenamiento de excepciones.

## Nota sobre el cálculo de costos

Se utilizan parámetros opcionales para realizar diferentes variantes de cálculo de costos con impuestos y descuentos. Python permite implementar esta flexibilidad sin utilizar la sobrecarga tradicional de métodos por firma.

## Autoría

Estudiante: Katherine Nicole Córdova Moreno.

Curso: Programación

Código del curso: 213023

Universidad Nacional Abierta y a Distancia - UNAD
