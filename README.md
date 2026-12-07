""" 
Universidad Nacional Abierta y a Distancia (UNAD) 
Curso: Fundamentos de Programación (213022) 
Fase 5 - Evaluación Final POA 
Problema 1: Evaluación del nivel de compromiso de sesiones de clientes. 
""" 
 
 
def calcular_compromiso(duracion: int, clics: int) -> str: 
    """ 
    Calcula la clasificación de compromiso de una sesión según su duración 
    (en segundos) y el número de clics realizados. 
    """ 
    if duracion > 180 and clics > 8: 
        return "Alto" 
    elif duracion < 60 or clics < 3: 
        return "Bajo" 
    else: 
        return "Medio" 
 
 
def generar_informe(sesiones: list) -> None: 
    """ 
    Recorre la matriz de sesiones y muestra en consola el informe con el 
    ID del cliente y su clasificación final de compromiso. 
    """ 
    print("=" * 45) 
    print("   INFORME DE COMPROMISO DE CLIENTES") 
    print("=" * 45) 
    print(f"{'ID del Cliente':<20} | {'Compromiso':<15}") 
    print("-" * 45) 
 
    for sesion in sesiones: 
        id_cliente = sesion[0] 
        duracion = sesion[1] 
        clics = sesion[2] 
 
        clasificacion = calcular_compromiso(duracion, clics) 
        print(f"{id_cliente:<20} | {clasificacion:<15}") 
 
    print("=" * 45) 
 
 
def main() -> None: 
    # Matriz de sesiones: [ID del Cliente, Duración (segundos), Número de clics] 
    matriz_sesiones = [ 
        ["CLI-001", 240, 12],  # Alto (duración > 180 y clics > 8) 
        ["CLI-002", 45, 5],    # Bajo (duración < 60) 
        ["CLI-003", 120, 2],   # Bajo (clics < 3) 
        ["CLI-004", 150, 6],   # Medio 
        ["CLI-005", 180, 8],   # Medio (en el límite, no supera > 180 ni > 8) 
        ["CLI-006", 310, 15],  # Alto (duración > 180 y clics > 8) 
    ] 
 
    generar_informe(matriz_sesiones) 
 
 
if __name__ == "__main__": 
    main() 

 
