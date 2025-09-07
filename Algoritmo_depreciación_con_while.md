Algoritmo Algoritmo_depreciación_con_while
	opt<-1
	valoractivo<-0
	años<-0
	Mientras opt >= 1 y opt <= 3 Hacer
		Escribir ('1-Leer valor')
		Escribir ('2-Leer años')
		Escribir ('3-Mostrar tabla')
		Escribir ('Otro-terminar')
		Leer opt
		
		si opt == 1 Entonces
			valoractivo = 0
			Mientras valoractivo <= 0 Hacer
				Escribir ('Escriba el valor del activo:')
				leer valoractivo
			FinMientras
		FinSi
		
		si opt == 2 Entonces
			años = 0
			Mientras años < 1 Hacer
				Escribir ('Escriba los años:')
				leer años
			FinMientras
		FinSi
		
		Si opt == 3 Entonces
			Escribir ('Encabezado')
			cnt<-1
			depr<-valoractivo / años
			Mientras cnt <= años Hacer
				aux<-depr * cnt
				Escribir (cnt, depr, valoractivo - aux, aux)
				cnt<-cnt + 1
			FinMientras
		sino 
			Escribir ('Se deben ejecutas primero la opcion uno y dos')
		FinSi
	FinMientras
FinAlgoritmo
