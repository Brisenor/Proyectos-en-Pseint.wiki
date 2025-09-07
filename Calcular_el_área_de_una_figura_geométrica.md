Algoritmo Problema_1_Calcular_el_área_de_una_figura_geométrica
	Escribir ("Elija la figura de la cual requiere el área")
	Escribir ("1) Triángulo")
	Escribir ("2) Círculo")
	Escribir ("3) Rectángulo")
	Escribir ("4) Cuadrado")
	Leer figura
	
	Si figura<=0 o figura>=5 Entonces
		Escribir ("Error, elija una figura existente.")
		leer figura
	sino 
		si figura = 1 Entonces
			Escribir ("Escriba la base")
			Leer basetriangulo
			Escribir ("Escriba la altura")
			Leer alturatriangulo 
			semitotaltriangulo=(basetriangulo*alturatriangulo)
			areatriangulo=semitotaltriangulo/2
			Escribir ("La área del triangulo es:"), areatriangulo
		FinSi
		si figura = 2 Entonces
			Escribir ("Escribe el radio del cìrculo")
			Leer radio
			areacirculo= PI *(radio)^2
			Escribir ("La área del circulo es:"), areacirculo
		FinSi
		si figura = 3 Entonces
			Escribir ("Escribe la base del rectángulo")
			Leer baserectangulo
			Escribir ("Escribe la altura del rectángulo")
			Leer alturarectangulo
			arearectangulo=baserectangulo*alturarectangulo
			Escribir ("La área del rectangulo es:"), arearectangulo
		FinSi
		si figura = 4 Entonces
			Escribir ("Escribe el largo de un lado del cuadrado")
			Leer lado
			areacuadrado= lado*lado
			Escribir ("La área del cuadrado es:"), areacuadrado
		FinSi
	FinSi
FinAlgoritmo