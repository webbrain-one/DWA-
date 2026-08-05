

> Este proyecto tiene una versión orientada a objetos (OOP) -> https://github.com/zlaazlaa/-DWA-
# Algoritmo de Planificación de Rutas DWA (Dynamic Window Approach)

Esta es una implementación en C++ del algoritmo de planificación de rutas DWA (Dynamic Window Approach). El algoritmo DWA es un método popular utilizado en robótica y vehículos autónomos para la planificación del movimiento en tiempo real. Tiene en cuenta las restricciones dinámicas del robot y los obstáculos del entorno para generar una trayectoria segura y eficiente hacia un destino determinado.

## Introducción

El algoritmo DWA está diseñado para calcular la velocidad y la velocidad angular óptimas de un robot, dado su estado actual y la posición de destino. Considera la velocidad máxima del robot, la velocidad angular máxima, la aceleración lineal máxima y la aceleración angular máxima como sus restricciones dinámicas.

## Uso

Para utilizar el algoritmo DWA, debes proporcionar un mapa del entorno donde opera el robot. El mapa debe representarse como un arreglo 2D, donde cada elemento representa un obstáculo o un espacio libre.

**Entrada:**

- `Map`: Un arreglo 2D que representa el mapa del entorno, donde los obstáculos se representan como '1' y los espacios libres como '0'.
- `Car_Coordinate`: La coordenada actual del robot en el mapa.
- `Now_Angle`: El ángulo actual del robot.
- `Now_Velocity`: La velocidad actual del robot.
- `Now_Angular_Velocity`: La velocidad angular actual del robot.
- `Car_Destination`: La coordenada de destino del robot en el mapa.
- `Model`: Una estructura `Bot_Model` que representa las restricciones dinámicas del robot.

**Salida:**

- `Target`: Una estructura `Pair` que contiene la velocidad objetivo y la velocidad angular objetivo óptimas que el robot debe seguir.

## Estructura del Código

El código está dividido en varias partes:

1. **Namespace y Constantes**: Definiciones de `namespace` y constantes utilizadas en el algoritmo.
2. **Estructuras**: Definiciones de varias estructuras utilizadas en el algoritmo, como `Bot_Model`, `Pair`, `Coordinate` y `Node`.
3. **Funciones de Ayuda**: Implementación de funciones auxiliares como `MIN`, `MAX`, `Calc_Dist`, `Legal_Coordinate`, `Get_Trajectory` y `Get_Dist_To_Obstacle`.
4. **Planificación de Rutas A\***: Implementación del algoritmo de planificación de rutas A* para encontrar una trayectoria segura y óptima.
5. **Función Principal**: La función principal que utiliza el algoritmo DWA para calcular la trayectoria óptima del robot.

## Ejemplo

A continuación se muestra un ejemplo de cómo utilizar el algoritmo DWA:

```cppCopy code#include <iostream>
// Add other necessary include statements here

// ... (Copy the main.cpp content here)

int main() {
    // Example map (represented as a 2D array)
    char MM[Max_Range][Max_Range] = {
        // Fill in your map data here
    };

    // Example coordinates and parameters
    Get_DWA_Answer::Coordinate Car_Coordinate = {0, 35};
    Get_DWA_Answer::Coordinate Car_Destination = {119, 35};
    double Angle = 50;
    double Velocity = 0;
    double Angular_Velocity = 0;
    Get_DWA_Answer::Bot_Model Model = {1.0, 60, 0.5, 60};

    // Call the DWA function to get the optimal target velocity and angular velocity
    Get_DWA_Answer::Pair Target = Get_DWA_Answer::DWA(MM, Car_Coordinate, Angle, Velocity, Angular_Velocity,
                                                     Car_Destination, Model);

    // Output the results
    std::cout << "Target Velocity: " << Target.Target_Velocity << std::endl;
    std::cout << "Target Angular Velocity: " << Target.Target_Angular_Velocity << std::endl;

    return 0;
}
```

Reemplaza los datos del mapa y las coordenadas de ejemplo con tus datos reales para utilizar el algoritmo DWA en tu aplicación específica.

## Nota

El código proporcionado es una implementación básica del algoritmo DWA y puede requerir una mayor optimización y refinamiento para casos de uso específicos. Además, este documento solo sirve como una breve descripción del código; no se incluyen explicaciones detalladas del algoritmo. Si necesitas comprender mejor el algoritmo DWA, se recomiendan recursos e investigaciones adicionales.

Para escenarios más complejos y aplicaciones del mundo real, considera integrar este código con tu sistema de robótica o vehículo autónomo y adaptarlo a tu hardware e inputs de sensores específicos.
