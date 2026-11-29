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

- `main.py`: ejecuta las operaciones de demostración.
- `entidades.py`: contiene las entidades y la clase Cliente.
- `servicios.py`: contiene los servicios especializados.
- `reservas.py`: administra las reservas.
- `gestor.py`: gestiona clientes, servicios y reservas.
- `excepciones.py`: contiene las excepciones personalizadas.
- `eventos.log`: registra eventos y errores.
- `salida_prueba.txt`: contiene la salida de ejecución del sistema.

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
- Herencia y polimorfismo.
- Manejo de excepciones personalizadas.
- Encadenamiento de excepciones.
- Registro de eventos y errores.
- Ejecución de 26 operaciones de demostración.

## Ejecución del proyecto

Se requiere Python 3.13 o compatible.

Desde la terminal, dentro de la carpeta del proyecto, ejecutar:

```powershell
py main.py
```

## Manejo de excepciones

El sistema implementa estructuras try, except, else y finally para controlar errores y permitir que la aplicación continúe funcionando.

También utiliza excepciones personalizadas y encadenamiento de excepciones.

## Nota sobre el cálculo de costos

Se utilizan parámetros opcionales para realizar diferentes variantes de cálculo de costos con impuestos y descuentos. Python permite implementar esta flexibilidad sin utilizar la sobrecarga tradicional de métodos por firma.

## Autoría

Proyecto académico individual desarrollado para el curso Programación 213023.
