Algoritmo Proyecto_Integrador
	//Autores: María Fernanda Domínguez Villaseñor, Octavio Moya Castro, Leonardo Briseño
	//
	Escribir "Menú de opciones:"
	Escribir "A. Mostrar el detalle del repositorio (la lista de datos)."
	Escribir "B. Buscar un registro de datos tomando en cuenta la posición que tiene en la lista."
	Escribir "C. Consulta un conjunto de registros tomando en cuenta las posiciones inicial y final en la lista."
	Escribir "D. Ingresar un nuevo registro de datos (se agrega al final de la lista)."
	Escribir "E. Remover un registro de datos existente indicando la posición que tiene en la lista."
	Escribir "F. Recargar el archivo."
	Escribir "G. Finalizar."
	
	Escribir ""
	Escribir "Seleccione una opción (A-G): "
	Leer opcion
	
	Si opcion = "A" Entonces
		Escribir "Se seleccionó la opción A: Mostrar el detalle del repositorio."
	SiNo
		Si opcion = "B" Entonces
			Escribir "Se seleccionó la opción B: Buscar un registro de datos."
		SiNo
			Si opcion = "C" Entonces
				Escribir "Se seleccionó la opción C: Consulta de un conjunto de registros."
			SiNo
				Si opcion = "D" Entonces
					Escribir "Se seleccionó la opción D: Ingresar un nuevo registro de datos."
				SiNo
					Si opcion = "E" Entonces
						Escribir "Se seleccionó la opción E: Remover un registro de datos."
					SiNo
						Si opcion = "F" Entonces
							Escribir "Se seleccionó la opción F: Recargar el archivo."
						SiNo
							Si opcion = "G" Entonces
								Escribir "Se seleccionó la opción G: Finalizar."
							SiNo
								Escribir "Opción no válida."
							FinSi
						FinSi
					FinSi
				FinSi
			FinSi
		FinSi
	FinSi
FinAlgoritmo