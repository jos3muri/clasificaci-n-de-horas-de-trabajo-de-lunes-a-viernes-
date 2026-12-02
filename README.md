# clasificaci-n-de-horas-de-trabajo-de-lunes-a-viernes-
UMBRAL_HORAS = 40
DIAS = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]

def pedir_numero_empleados():
    while True:
        try:
            n = int(input("¿Cuántos empleados desea registrar? (mínimo 4): "))
            if n >= 4:
                return n
            print("  Debe ser mayor o igual a 4.")
        except ValueError:
            print("  Entrada inválida. Escribe un número entero.")

def pedir_nombre():
    while True:
        nombre = input("Nombre del empleado: ").strip()
        if not nombre:
            print("  El nombre no puede estar vacío.")
        elif not all(c.isalpha() or c.isspace() for c in nombre):
            print("  El nombre debe ser texto (sin números ni símbolos).")
        else:
            return nombre

def pedir_horas(mensaje):
    while True:
        try:
            horas = float(input(mensaje))
            if 0 <= horas <= 24:
                return horas
            print("  Las horas deben estar entre 0 y 24.")
        except ValueError:
            print("  Entrada inválida. Escribe un número.")

def clasificar(total):
    if total > UMBRAL_HORAS:
        return "Sobretiempo"
    return "Horario estándar"

def construir_matriz(n):
    matriz = []
    for i in range(n):
        print(f"\n--- Empleado {i + 1} ---")
        nombre = pedir_nombre()

        total = 0
        for dia in DIAS:
            total += pedir_horas(f"  Horas del {dia}: ")

        matriz.append([nombre, total, clasificar(total)])
    return matriz

def imprimir_matriz(matriz):
    print("\n" + "=" * 52)
    print(f"{'Nombre de empleado':<22}{'Total de horas':<18}{'Clasificación'}")
    print("-" * 52)
    for nombre, total, clasificacion in matriz:
        print(f"{nombre:<22}{total:<18g}{clasificacion}")
    print("=" * 52)

def main():
    n = pedir_numero_empleados()
    matriz = construir_matriz(n)
    imprimir_matriz(matriz)

if __name__ == "__main__":
    main()
código Python que clasifica horas de trabajo de minimo 4 trabajadores  durante los días entre semana (lunes a viernes) y los clasifica como estándar o sobretiempo de acuerdo al total de esas horas trabajadas   
