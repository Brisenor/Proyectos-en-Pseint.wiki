Algoritmo Primer_Algoritmo
	Escribir "¿Cuantos metros de frentre tiene su terreno ?"
	Leer frente
	Escribir "¿Cuantos metros de fondo tiene?"
	Leer fondo
	costo_polines=55
	costo_alambre_metro=3
	perimetro = (2*frente) + (2*fondo)
	total_metro_alambre=perimetro*3
	//voy a usar intermedio pa saber si necesito un polin en las esquinas
	total_polines=perimetro / 3
	intermedio=perimetro % 3
	Si total_pilones <> intermedio Entonces
		IItotal=total_polines + 1
	Fin Si
	
	precio_polines = total_polines * 55
	
	precio_alambre = total_metro_alambre * 3
	
	precio_cercar = precio_alambre + precio_polines
	
	Escribir total_polines " Polines"
	Escribir total_metro_alambre " Metros de alambre"
	Escribir precio_polines " Pesos"
	Escribir precio_alambre " Pesos"
	Escribir precio_cercar " Pesos"
	
FinAlgoritmo

