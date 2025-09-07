Algoritmo Calcular_descuento_por_tipo_de_cliente

	Escribir("¿Qué tipo de cliente es usted?")
	Escribir ("1) Nuevo") 
	Escribir ("2) Regular") 
	Escribir ("3) VIP") 
	Leer tipo_cliente
	
	Escribir ("Ingrese el precio original del producto")
	Leer preciooriginal
	
	Si precio > 0 Entonces
        Escribir "No jala: El precio debe ser mayor que 0."
	FinSi

Escribir("Seleccione la cantidad de productos a comprar")
Leer cantidad
	
	Si cantidad >= 5 Y cantidad <= 9 Entonces
		descuento1 <- 0.90
	FinSi
	
	Si cantidad >= 10 Y cantidad <= 19 Entonces
		descuento<- 0.85
	FinSi
	
	Si cantidad >= 20 Entonces
		descuento<- 0.80
	FinSi
	
	Si tipo_cliente = 3 Entonces
		descuento2 <- 0.80  
	FinSi
	
	Si tipo_cliente = 2 Entonces
		descuento2 <- 0.90  
	FinSi
	
	Si tipo_cliente = 1 Entonces
		descuento2 <- 1 
	FinSi
	
	Semitotal=preciooriginal * cantidad
	totaldescuento=semitotal * descuento
	total=totaldescuento * descuento2
	precioarticulo=preciooriginal * descuento * descuento2
	
	
	Escribir "Precio antes de descuento:", Semitotal
	Escribir "Precio del articulo indivicual: ", preciooriginal
	Escribir "Cantidad de productos: ", cantidad
	Escribir "Descuento por cantidad: ", descuento, " por pieza"
	Escribir "Descuento por tipo de cliente: ", descuento2, " por pieza"
	Escribir "Precio por pieza con descuentos: ", precioarticulo
	Escribir "Total a pagar: ", total
	
FinAlgoritmo