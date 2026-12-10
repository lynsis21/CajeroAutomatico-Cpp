# Simulador de Cajero Automático (ATM) en C++

Programa de consola que simula un cajero automático. Fue desarrollado como proyecto del curso **Algoritmos** de Ingeniería en Sistemas (Universidad Mariano Gálvez).

Es un proyecto educativo. No se conecta a ningún banco y todas las cuentas son ficticias.

## Qué hace

- Inicio de sesión con número de cuenta y PIN.
- Bloqueo de la cuenta después de 3 intentos fallidos.
- Consulta de saldo.
- Depósitos y retiros, con validación de montos.
- Transferencias entre cuentas.
- Cambio de PIN, con confirmación.
- Reporte administrativo: cuenta con mayor saldo y saldo total.

## Cuentas de prueba

| Cuenta | PIN  | Saldo inicial |
|--------|------|---------------|
| 1001   | 1234 | Q1,500.00     |
| 1002   | 2345 | Q2,000.00     |
| 1003   | 3456 | Q3,500.00     |
| 1004   | 4567 | Q800.00       |

Los datos no se guardan en archivos. Al volver a ejecutar el programa, todo regresa a estos valores.

## Cómo ejecutarlo

Necesitas un compilador de C++ (por ejemplo `g++`) o el IDE CLion.

```
g++ -o cajero src/main.cpp
./cajero
```

En Windows, el ejecutable se llama `cajero.exe`.

## Estructura del repositorio

| Ruta | Contenido |
|------|-----------|
| `src/main.cpp` | Código fuente del simulador |
| `docs/Manual_Usuario.pdf` | Manual de usuario |
| `docs/Plan_Pruebas_15_Casos.docx` | Plan de pruebas con 15 casos y sus resultados |
| `docs/Pseudocodigo.txt` | Pseudocódigo del programa |
| `docs/Diagrama_de_Flujo.jpeg` | Diagrama de flujo |

## Tecnologías

C++ · CLion
