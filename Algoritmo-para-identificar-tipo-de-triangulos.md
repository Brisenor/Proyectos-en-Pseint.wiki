Algoritmo Tipodetriandulos
	Escribir ("Escriba lado x")
	leer lx
	
	Escribir ("Escriba lado y")
	Leer ly
	
	Escribir ("Escriba lado z")
	Leer lz
	
	si lx > 0 y ly > 0 y Lz > 0 y (lx + ly) > lz y (lx + lz) >ly y (ly + lz) > lx Entonces
		si lx == ly y ly == lz entonces 
			Escribir ("Es un triangulo equilatero")
		sino 
			si lx == ly o lz == lx o ly == lz Entonces
				escribir ("Isoseles")
			SiNo
				Escribir ("Escaleno")
				
			FinSi
		FinSi
	sino 
		escribir ("No valido")
	FinSi
	
	
FinAlgoritmo