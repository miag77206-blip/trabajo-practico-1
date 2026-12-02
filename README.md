# trabajo-practico-1

	Algoritmo Ejercicio_01
		
		Definir precioPlaca, precioProcesador, precioRAM Como Real
		Definir cantPlaca, cantProcesador, cantRAM, totalComponentes Como Entero
		Definir subtotalBruto, descuento, baseImponible, iva, percepcion, totalFinal Como Real
		
		Escribir "=== COTIZACION DE HARDWARE ==="
		
		Escribir "Ingrese precio de una Placa Madre:"
		Leer precioPlaca
		Escribir "Ingrese cantidad de Placas Madre:"
		Leer cantPlaca
		
		Escribir "Ingrese precio de un Procesador:"
		Leer precioProcesador
		Escribir "Ingrese cantidad de Procesadores:"
		Leer cantProcesador
		
		Escribir "Ingrese precio de un modulo de RAM:"
		Leer precioRAM
		Escribir "Ingrese cantidad de modulos de RAM:"
		Leer cantRAM
		
		totalComponentes <- cantPlaca + cantProcesador + cantRAM
		
		subtotalBruto <- (precioPlaca * cantPlaca) + (precioProcesador * cantProcesador) + (precioRAM * cantRAM)
		
		Si totalComponentes > 10 Entonces
			descuento <- subtotalBruto * 0.05
		SiNo
			descuento <- 0
		FinSi
		
		baseImponible <- subtotalBruto - descuento
		
		iva <- baseImponible * 0.21
		
		percepcion <- (baseImponible + iva) * 0.025
		
		totalFinal <- baseImponible + iva + percepcion
		
		Escribir ""
		Escribir "=== COMPROBANTE ==="
		Escribir "Subtotal Bruto: ", subtotalBruto
		Escribir "Descuento Aplicado: ", descuento
		Escribir "Base Imponible: ", baseImponible
		Escribir "IVA (21): ", iva
		Escribir "Percepcion IIBB (2.5%): ", percepcion
		Escribir "TOTAL FINAL A PAGAR: ", totalFinal
		
FinAlgoritmo


Algoritmo Ejercicio_02
	
	Definir distancia, velocidad, consumo, capacidadTanque, costoLitro Como Real
	Definir litrosNecesarios, costoViaje Como Real
	Definir paradas, horas, minutos Como Entero
	
	Escribir "=== REPORTE LOGISTICO ==="
	
	Escribir "Ingrese distancia total en km:"
	Leer distancia
	
	Escribir "Ingrese velocidad media en km/h:"
	Leer velocidad
	
	Escribir "Ingrese consumo en litros cada 100 km:"
	Leer consumo
	
	Escribir "Ingrese capacidad del tanque en litros:"
	Leer capacidadTanque
	
	Escribir "Ingrese costo por litro:"
	Leer costoLitro
	
	litrosNecesarios <- (distancia * consumo) / 100
	
	costoViaje <- litrosNecesarios * costoLitro
	
	// Cantidad de paradas necesarias para cargar combustible
	paradas <- TRUNC(litrosNecesarios / capacidadTanque)
	
	Si litrosNecesarios MOD capacidadTanque = 0 Entonces
		paradas <- paradas - 1
	FinSi
	
	// Calculo del tiempo
	horas <- TRUNC(distancia / velocidad)
	minutos <- TRUNC(((distancia / velocidad) - horas) * 60)
	
	Escribir ""
	Escribir "=== RESULTADOS ==="
	Escribir "Litros requeridos: ", litrosNecesarios
	Escribir "Costo del viaje: ", costoViaje
	Escribir "Paradas de recarga: ", paradas
	Escribir "Duracion: ", horas, " horas y ", minutos, " minutos"
	
FinAlgoritmo


			Ejercicio 3 ? Divisas e Impuestos
			Algoritmo Ejercicio_03
				
				Definir pesos, cotizacion, comision, montoNeto Como Real
				Definir impuestoPAIS, percepcion, dolares, pesosTotales, tipoCambioEfectivo Como Real
				
				Escribir "=== SIMULADOR DE DIVISAS ==="
				
				Escribir "Ingrese monto disponible en Pesos Argentinos:"
				Leer pesos
				
				Escribir "Ingrese cotizacion oficial del dolar:"
				Leer cotizacion
				
				// Comision bancaria
				comision <- pesos * 0.03
				
				// Dinero que queda para convertir
				montoNeto <- pesos - comision
				
				// Impuestos
				impuestoPAIS <- montoNeto * 0.30
				percepcion <- montoNeto * 0.30
				
				// Monto total utilizado para comprar dolares
				pesosTotales <- montoNeto + impuestoPAIS + percepcion
				
				// Dolares recibidos
				dolares <- montoNeto / cotizacion
				
				// Tipo de cambio efectivo
				tipoCambioEfectivo <- pesosTotales / dolares
				
				Escribir ""
				Escribir "=== DESGLOSE ==="
				Escribir "Monto original: ", pesos
				Escribir "Comision bancaria (3%): ", comision
				Escribir "Monto neto a convertir: ", montoNeto
				Escribir "Impuesto PAIS (30%): ", impuestoPAIS
				Escribir "Percepcion Ganancias (30%): ", percepcion
				Escribir "Pesos totales utilizados: ", pesosTotales
				Escribir "Dolares adjudicados: USD ", dolares
				Escribir "Tipo de cambio efectivo: ", tipoCambioEfectivo
				
FinAlgoritmo

Algoritmo Ejercicio_04
	
	Definir parcial1, parcial2, trabajo Como Real
	Definir asistencia, promedio, notaMaxima, notaMinima Como Real
	Definir condicion Como Caracter
	
	Escribir "=== BOLETIN ACADEMICO ==="
	
	Escribir "Ingrese nota del Parcial 1:"
	Leer parcial1
	
	Escribir "Ingrese nota del Parcial 2:"
	Leer parcial2
	
	Escribir "Ingrese nota del Trabajo Practico Integrador:"
	Leer trabajo
	
	Escribir "Ingrese porcentaje de asistencia:"
	Leer asistencia
	
	// Promedio ponderado
	promedio <- (parcial1 * 0.30) + (parcial2 * 0.30) + (trabajo * 0.40)
	
	// Nota maxima
	notaMaxima <- parcial1
	
	Si parcial2 > notaMaxima Entonces
		notaMaxima <- parcial2
	FinSi
	
	Si trabajo > notaMaxima Entonces
		notaMaxima <- trabajo
	FinSi
	
	// Nota minima
	notaMinima <- parcial1
	
	Si parcial2 < notaMinima Entonces
		notaMinima <- parcial2
	FinSi
	
	Si trabajo < notaMinima Entonces
		notaMinima <- trabajo
	FinSi
	
	// Condicion
	Si promedio >= 7 Y asistencia >= 75 Entonces
		condicion <- "Promocionado"
	SiNo
		Si promedio >= 4 Y asistencia >= 60 Entonces
			condicion <- "Regular"
		SiNo
			condicion <- "Libre"
		FinSi
	FinSi
	
	Escribir ""
	Escribir "=== RESULTADOS ==="
	Escribir "Nota maxima: ", notaMaxima
	Escribir "Nota minima: ", notaMinima
	Escribir "Promedio ponderado: ", promedio
	Escribir "Asistencia: ", asistencia, "%"
	Escribir "Condicion final: ", condicion
	
FinAlgoritmo
		Algoritmo Ejercicio_05
			
			Definir diaNac, mesNac, anioNac Como Entero
			Definir diaAct, mesAct, anioAct Como Entero
			Definir diasNacimiento, diasActual, diferencia Como Entero
			Definir anios, meses, dias Como Entero
			
			Escribir "=== CALCULO DE EDAD ==="
			
			Escribir "Ingrese dia de nacimiento:"
			Leer diaNac
			
			Escribir "Ingrese mes de nacimiento:"
			Leer mesNac
			
			Escribir "Ingrese año de nacimiento:"
			Leer anioNac
			
			Escribir "Ingrese dia actual:"
			Leer diaAct
			
			Escribir "Ingrese mes actual:"
			Leer mesAct
			
			Escribir "Ingrese año actual:"
			Leer anioAct
			
			// Convertimos las fechas a una cantidad aproximada de dias
			diasNacimiento <- anioNac * 365 + mesNac * 30 + diaNac
			diasActual <- anioAct * 365 + mesAct * 30 + diaAct
			
			diferencia <- diasActual - diasNacimiento
			
			// Convertimos nuevamente a años, meses y dias
			anios <- TRUNC(diferencia / 365)
			diferencia <- diferencia MOD 365
			
			meses <- TRUNC(diferencia / 30)
			dias <- diferencia MOD 30
			
			Escribir ""
			Escribir "=== FICHA CRONOLOGICA ==="
			Escribir "Edad: ", anios, " años, ", meses, " meses y ", dias, " dias."
			Escribir "Total de dias transcurridos: ", diasActual - diasNacimiento
			
FinAlgoritmo

Algoritmo Ejercicio_06
	
	Definir abono, gbIncluidos, gbConsumidos, valorGBExtra Como Real
	Definir excedente, montoExceso, subtotal, recargo, total Como Real
	Definir estado Como Entero
	
	Escribir "=== FACTURA DE INTERNET ==="
	
	Escribir "Ingrese costo del abono basico:"
	Leer abono
	
	Escribir "Ingrese GB incluidos en el plan:"
	Leer gbIncluidos
	
	Escribir "Ingrese GB consumidos:"
	Leer gbConsumidos
	
	Escribir "Ingrese valor por GB extra:"
	Leer valorGBExtra
	
	Escribir "Ingrese estado de pago:"
	Escribir "1 - En termino"
	Escribir "2 - Fuera de termino"
	Leer estado
	
	Si gbConsumidos > gbIncluidos Entonces
		excedente <- gbConsumidos - gbIncluidos
		montoExceso <- excedente * valorGBExtra
	SiNo
		excedente <- 0
		montoExceso <- 0
	FinSi
	
	subtotal <- abono + montoExceso
	
	Si estado = 2 Entonces
		recargo <- subtotal * 0.12
	SiNo
		recargo <- 0
	FinSi
	
	total <- subtotal + recargo
	
	Escribir ""
	Escribir "=== DETALLE DE FACTURA ==="
	Escribir "Cargo basico: ", abono
	Escribir "GB excedentes: ", excedente
	Escribir "Monto por exceso: ", montoExceso
	Escribir "Recargo por mora: ", recargo
	Escribir "TOTAL NETO: ", total
	
FinAlgoritmo

Algoritmo Ejercicio_07
	
	Definir ritmo, horas, porcentajeMerma Como Real
	Definir produccionBruta, botellasDefectuosas, produccionNeta Como Entero
	Definir palets, cajasSobrantes, botellasSueltas Como Entero
	Definir cajasTotales, restoBotellas Como Entero
	
	Escribir "=== BALANCE DE PRODUCCION ==="
	
	Escribir "Ingrese ritmo de produccion (botellas por hora):"
	Leer ritmo
	
	Escribir "Ingrese horas trabajadas:"
	Leer horas
	
	Escribir "Ingrese porcentaje de mermas:"
	Leer porcentajeMerma
	
	produccionBruta <- TRUNC(ritmo * horas)
	
	botellasDefectuosas <- TRUNC(produccionBruta * porcentajeMerma / 100)
	
	produccionNeta <- produccionBruta - botellasDefectuosas
	
	// Cada caja tiene 24 botellas
	cajasTotales <- TRUNC(produccionNeta / 24)
	
	// Cada palet tiene 12 cajas
	palets <- TRUNC(cajasTotales / 12)
	
	cajasSobrantes <- cajasTotales MOD 12
	
	botellasSueltas <- produccionNeta MOD 24
	
	Escribir ""
	Escribir "=== RESULTADOS ==="
	Escribir "Botellas producidas: ", produccionBruta
	Escribir "Botellas descartadas: ", botellasDefectuosas
	Escribir "Botellas netas utilizables: ", produccionNeta
	Escribir "Palets completos: ", palets
	Escribir "Cajas sobrantes: ", cajasSobrantes
	Escribir "Botellas sueltas: ", botellasSueltas
	
FinAlgoritmo

Algoritmo Ejercicio_08
	
	Definir A, B, hipotenusa Como Real
	Definir perimetro, area Como Real
	Definir anguloA, anguloB Como Real
	Definir pi Como Real
	
	Escribir "=== FICHA DEL TRIANGULO ==="
	
	Escribir "Ingrese longitud del Cateto A:"
	Leer A
	
	Escribir "Ingrese longitud del Cateto B:"
	Leer B
	
	pi <- 3.14159265359
	
	hipotenusa <- RAIZ(A^2 + B^2)
	
	perimetro <- A + B + hipotenusa
	
	area <- (A * B) / 2
	
	// Angulos en grados
	anguloA <- ATAN(A / B) * (180 / pi)
	anguloB <- ATAN(B / A) * (180 / pi)
	
	Escribir ""
	Escribir "=== RESULTADOS ==="
	Escribir "Cateto A: ", A
	Escribir "Cateto B: ", B
	Escribir "Hipotenusa: ", hipotenusa
	Escribir "Perimetro: ", perimetro
	Escribir "Area: ", area
	Escribir "Angulo A: ", anguloA, " grados"
	Escribir "Angulo B: ", anguloB, " grados"
	Escribir "Angulo recto: 90 grados"
	
FinAlgoritmo
	Algoritmo Ejercicio_09
		
		Definir montoOriginal, variacion, totalFinal, cuota Como Real
		Definir medioPago Como Entero
		Definir descripcion Como Caracter
		
		Escribir "=== PUNTO DE VENTA ==="
		
		Escribir "Ingrese monto total de la compra:"
		Leer montoOriginal
		
		Escribir ""
		Escribir "Seleccione medio de pago:"
		Escribir "1 - Efectivo"
		Escribir "2 - Debito"
		Escribir "3 - Tarjeta credito 1 pago"
		Escribir "4 - Tarjeta credito 3 cuotas"
		Escribir "5 - Tarjeta credito 6 cuotas"
		Leer medioPago
		
		Segun medioPago Hacer
			
			1:
				variacion <- montoOriginal * 0.15 * (-1)
				totalFinal <- montoOriginal - (montoOriginal * 0.15)
				descripcion <- "Descuento 15%"
				
			2:
				variacion <- montoOriginal * 0.05 * (-1)
				totalFinal <- montoOriginal - (montoOriginal * 0.05)
				descripcion <- "Descuento 5%"
				
			3:
				variacion <- 0
				totalFinal <- montoOriginal
				descripcion <- "Sin variacion"
				
			4:
				variacion <- montoOriginal * 0.10
				totalFinal <- montoOriginal + variacion
				descripcion <- "Recargo 10%"
				cuota <- totalFinal / 3
				
			5:
				variacion <- montoOriginal * 0.22
				totalFinal <- montoOriginal + variacion
				descripcion <- "Recargo 22%"
				cuota <- totalFinal / 6
				
			De Otro Modo:
				Escribir "Medio de pago incorrecto."
				
		FinSegun
		
		Escribir ""
		Escribir "=== DETALLE DE OPERACION ==="
		Escribir "Monto original: ", montoOriginal
		Escribir "Variacion financiera: ", variacion
		Escribir descripcion
		Escribir "Total final: ", totalFinal
		
		Si medioPago = 4 Entonces
			Escribir "Valor de cada cuota: ", cuota
		FinSi
		
		Si medioPago = 5 Entonces
			Escribir "Valor de cada cuota: ", cuota
		FinSi
		
FinAlgoritmo

Algoritmo Ejercicio_10
	
	Definir sueldoBasico, horas50, horas100 Como Real
	Definir valorHora, extra50, extra100 Como Real
	Definir horasExtrasTotal, sueldoBruto Como Real
	Definir jubilacion, obraSocial, ley19032 Como Real
	Definir totalDeducciones, sueldoNeto Como Real
	
	Escribir "=== RECIBO DE SUELDO ==="
	
	Escribir "Ingrese sueldo basico:"
	Leer sueldoBasico
	
	Escribir "Ingrese cantidad de horas extras al 50%:"
	Leer horas50
	
	Escribir "Ingrese cantidad de horas extras al 100%:"
	Leer horas100
	
	// Valor de una hora normal
	valorHora <- sueldoBasico / 160
	
	// Calculo de horas extras
	extra50 <- valorHora * 1.50 * horas50
	extra100 <- valorHora * 2 * horas100
	
	horasExtrasTotal <- extra50 + extra100
	
	sueldoBruto <- sueldoBasico + horasExtrasTotal
	
	// Deducciones
	jubilacion <- sueldoBruto * 0.11
	obraSocial <- sueldoBruto * 0.03
	ley19032 <- sueldoBruto * 0.03
	
	totalDeducciones <- jubilacion + obraSocial + ley19032
	
	sueldoNeto <- sueldoBruto - totalDeducciones
	
	Escribir ""
	Escribir "=== HABERES ==="
	Escribir "Sueldo basico: $", sueldoBasico
	Escribir "Horas extras al 50%: $", extra50
	Escribir "Horas extras al 100%: $", extra100
	Escribir "Total horas extras: $", horasExtrasTotal
	Escribir "Sueldo bruto: $", sueldoBruto
	
	Escribir ""
	Escribir "=== RETENCIONES ==="
	Escribir "Jubilacion (11%): ", jubilacion
	Escribir "Obra Social (3%): ", obraSocial
	Escribir "Ley 19.032 (3%): ", ley19032
	Escribir "Total deducciones: ", totalDeducciones
	
	Escribir ""
	Escribir "SUELDO NETO A COBRAR: ", sueldoNeto
	
FinAlgoritmo
