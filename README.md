# Programa-horas-trabajadas
programa para el conteo de horas trabajadas en una semana

for i in  range(4):
    
    nombre = input(f"\nNombre del trabajador{i+1} :  ")
    lunes = int(input("Lunes :   "))
    Martes = int(input("Martes  :   "))
    Miercoles = int(input("Miercoles :  "))
    Jueves = int(input("Jueves :  "))
    Viernes = int(input("Viernes :  "))
    
    suma = lunes + Martes + Miercoles + Jueves + Viernes
    
    print("\ntrabajador :", nombre)
    print("Horas trabajadas =", suma)
    
    if suma > 40:
        print("Sobre tiempo")
        
    else:
        print("Horario estandar")
        
