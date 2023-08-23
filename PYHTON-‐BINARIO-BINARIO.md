

CODIGO EN PYTHON LINK DE COMPILADOR ONLINE 👍  https://onlinegdb.com/N_zNBsmee

#ASIGNATURA:ORGANIZACIÒN Y DISEÑO DE COMPUTADORA
#PROFESOR  :ISMAEL JIMENEZ SANCHEZ "TUXTTER"
#TAREA: PROGRAMA PARA CONVERTIR DE DECIMAL A BINARIO Y VICERVESA
#23/08/2023
def decimal_to_binary(decimal):
    return bin(decimal)[2:]

def binary_to_decimal(binary):
    return int(binary, 2)

def main():
    while True:
        print("Menu:")
        print("1. Convertir de decimal a binario")
        print("2. Convertir de binario a decimal")
        print("3. Salir")
        
        choice = input("Elige una opción (1/2/3): ")

        if choice == "1":
            decimal = int(input("Ingresa un número decimal: "))
            binary = decimal_to_binary(decimal)
            print(f"La representación binaria de {decimal} es: {binary}")
        elif choice == "2":
            binary = input("Ingresa un número binario: ")
            decimal = binary_to_decimal(binary)
            print(f"El valor decimal de {binary} es: {decimal}")
        elif choice == "3":
            print("Saliendo del programa.")
            break
        else:
            print("Opción no válida. Por favor, elige 1, 2 o 3.")

if __name__ == "__main__":
    main()


