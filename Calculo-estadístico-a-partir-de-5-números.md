Algoritmo Calculo_Estadistico
    Definir num1, num2, num3, num4, num5, opcion Como Entero
    Definir promedio Como Real
	
    Escribir "Ingrese 5 números enteros positivos (entre 1 y 1000):"
    Leer num1, num2, num3, num4, num5
	
    Si (num1 < 1 O num1 > 1000) O (num2 < 1 O num2 > 1000) O (num3 < 1 O num3 > 1000) O (num4 < 1 O num4 > 1000) O (num5 < 1 O num5 > 1000) Entonces
        Escribir "Error: Todos los números deben estar entre 1 y 1000."
    Sino
        Escribir "Seleccione una opción:"
        Escribir "1) Promedio"
        Escribir "2) Número mayor"
        Escribir "3) Número menor"
        Escribir "4) Números pares"
        Escribir "5) Números impares"
        Leer opcion
	Finsi
Segun opcion Hacer
		1:
			suma <- (num1+num2+num3+num4+num5)
                promedio <- suma / 5
                Escribir "El promedio es: ", promedio
		2:
				x=numgrandote
                Si num1 > num2 Entonces
					num1=x
				FinSi
				Si num2>num3 Entonces
					num2=x
				FinSi
				Si num3>num4 Entonces
					num3=x
				FinSi
				Si num4>num5 Entonces
				num4=x
			FinSi
			Si num5>num1 Entonces
				num5=x
			FinSi
			Escribir "El número mayor es: ", x
		3:
			x=numchiquito
			Si num1<num2 Entonces
				num1=x
			FinSi
			Si num2<num3 Entonces
				num2=x
			FinSi
			Si num3<num4 Entonces
				num3=x
			FinSi
			Si num4<num5 Entonces
				num4=x
			FinSi
			Si num5<num1 Entonces
				num5=x
			FinSi
			Escribir "El número menor es: ", numchiquito
		4: 
				Escribir "Los números pares son:"
				si num1 MOD 2 = 0 Entonces
				Escribir "El número ", num1, " es Par."
				FinSi
				si num2 MOD 2 = 0 Entonces
				Escribir "El número ", num2, " es Par."
				FinSi
				si num3 MOD 2 = 0 Entonces
				Escribir "El número ", num3, " es Par."
				FinSi
				si num4 MOD 2 = 0 Entonces
				Escribir "El número ", num4, " es Par."
				FinSi
				si num5 MOD 2 = 0 Entonces
				Escribir "El número ", num5, " es Par."
				FinSi
		5:
			Escribir "Los números impares son:"
			si num1 MOD 2 <> 0 Entonces
				Escribir "El número ", num1, " es impar."
			FinSi
			si num2 MOD 2 <> 0 Entonces
				Escribir "El número ", num2, " es impar."
			FinSi
			si num3 MOD 2 <> 0 Entonces
				Escribir "El número ", num3, " es impar."
			FinSi
			si num4 MOD 2 <> 0 Entonces
				Escribir "El número ", num4, " es impar."
			FinSi
			si num5 MOD 2 <> 0 Entonces
				Escribir "El número ", num5, " es Impar."
			FinSi
				
				
		De Otro Modo:
			Escribir "Opción inválida."
	FinSegun
FinAlgoritmo
