# ALGORITMOS-Q1
ESTE ALGORITMO SE CREO PARA  LA TAREA DE LA  MATERIA DE ALGORITMOS DE UKUEPA
# 1. Descripción del caso
Un centro de datos registra la temperatura de N servidores al cierre del trabajo. El algoritmo solicita la cantidad de servidores, captura la temperatura de cada uno y verifica que cada lectura esté dentro del rango permitido de 0 °C a 100 °C. Después calculara la temperatura promedio e identifica cuál servidor registró la temperatura más alta. Finalmente muestra el promedio y el número del servidor con la mayor temperatura.
# Entradas
Cantidad de servidores (N).
Temperatura de cada servidor.
# Proceso
Validar que cada temperatura esté entre 0 y 100.
Guardar las temperaturas en un arreglo.
Sumar todas las temperaturas.
Calcular el promedio.
Encontrar la temperatura más alta y el servidor donde se registró.
# Salidas
Temperatura promedio.
Temperatura máxima.
Número del servidor con la temperatura más alta.
# 2 Pseudocódigo completo
ALGORITMO MonitoreoTemperatura

DEFINIR N, i, servidorMayor COMO ENTERO
DEFINIR suma, promedio, mayor COMO REAL
DEFINIR temperatura[100] COMO REAL

ESCRIBIR "Ingrese la cantidad de servidores:"
LEER N

suma <- 0

PARA i <- 1 HASTA N HACER

    REPETIR
        ESCRIBIR "Ingrese la temperatura del servidor ", i
        LEER temperatura[i]
    HASTA QUE temperatura[i] >= 0 Y temperatura[i] <= 100

    suma <- suma + temperatura[i]

    SI i = 1 ENTONCES
        mayor <- temperatura[i]
        servidorMayor <- i
    SINO
        SI temperatura[i] > mayor ENTONCES
            mayor <- temperatura[i]
            servidorMayor <- i
        FIN SI
    FIN SI

FIN PARA

promedio <- suma / N

ESCRIBIR "Temperatura promedio: ", promedio
ESCRIBIR "Temperatura más alta: ", mayor
ESCRIBIR "Servidor con mayor temperatura: ", servidorMayor

FIN ALGORITMO
# 3 DIAGRAMA DE FLUJO
https://drive.google.com/file/d/1H-UV09P5giky5fYpseSv1lobZYuKvzpf/view?usp=sharing
# 4 Tabla de trazado
https://drive.google.com/file/d/1H-UV09P5giky5fYpseSv1lobZYuKvzpf/view?usp=sharing

se anexa la tabla por una pagina extra en la hoja del diagrama


