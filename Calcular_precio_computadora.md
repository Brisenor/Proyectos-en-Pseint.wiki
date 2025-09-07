Algoritmo Calcular_precio_computadora

	Escribir("Seleccione la cantidad de memoria RAM") 
	Escribir(" 1) 1 GigaByte") 
	Escribir(" 2) 2 GigaBvtes") 
	Escribir(" 3) 4 GigaBvtes") 
	Leer opcRAM
	
	
	Escribir("Seleccione la cantidad de espacio en disco duro")
	Escribir(" 1) 300 GigaBytes") 
	Escribir(" 2) 600 GigaBytes") 
	Escribir(" 3) 900 GigaBytes") 
	Leer opcDD
	
	Escribir("Seleccione la velocidad del procesador") 
	Escribir("1) 1.5 GigaHertz") 
	Escribir("2) 2.0 GigaHertz") 
	Escribir("3) 2.5 GigaHertz") 
	Leer opcVel
	
	Costo=4000
	
	Si opcRAM == 1 Entonces 
		Costo = Costo + 1000 
	FinSi 
	Si opcRAM = 2 Entonces 
		Costo = Costo +2000 
	FinSi 
	Si opcRAM == 3 Entonces 
		Costo = Costo +1000
	FinSi
	
	
	Si opcRAM == 1 Entonces 
		Costo = Costo + 1000 
	FinSi 
	Si opcRAM = 2 Entonces 
		Costo = Costo +2000 
	FinSi 
	Si opcRAM == 3 Entonces 
		Costo = Costo +1000
	FinSi
FinAlgoritmo
