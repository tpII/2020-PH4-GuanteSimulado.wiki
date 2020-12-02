Bienvenidos a la bitácora del proyecto PH.4 Guante Simulado!

10/10/2020 - Se creó la presentación de diapositivas del Plan de Proyecto. Aquí el link a Google Drive de la presentación en MP4:  
https://drive.google.com/file/d/1Z6lXesz5uTa6NAHfnAtXJE5gmK6m95Vc/

17/10/2020 - Durante esta semana se realizó la obtención de datos del MPU6050, en especial con un análisis de la [librería de kriswiner](https://github.com/kriswiner/MPU6050) propuesta por la cátedra.  
En ella observamos que los valores crudos que se leen de los registros del acelerómetro y del giroscopio se guardan en un arreglo de datos, y luego se transforma el MSB y LSB en un valor de 16 bits con signo.

[Registros giroscopio](https://ibb.co/qsbwPwb)  
[Registros acelerómetro](https://ibb.co/xF10k29)  

Para la próxima semana, se espera tener una simulación demostrativa con datos, con los cálculos de yaw, pitch y roll.

22/10/2020 - Intentamos hallar los valores para la simulación pero no encontramos nada.  
Investigando cómo funciona Processing logramos crear dos gráficos 3D (cuyo código se encuentra en el repositorio).  
La idea era teniendo el MPU6050, tomar los valores, calcular los ángulos yaw, pitch y roll. Pretendíamos usar un filtro complementario en base a la siguiente fórmula:  
  
ángulo = 0.98 * (ángulo + ánguloGiro * delta T) + 0.02 * ánguloAcelerómetro  
  
El filtro complementario es la unión de dos filtros (el paso alto del giroscopio y el paso bajo del acelerómetro), podríamos cambiar los valores 0.98 y 0.02 siempre y cuando entre los dos sumen 1.  
  
Al no tener valores para calcular los ángulos, se concordó utilizar una simulación en Processing para obtener los valores de la posición en base a la posición del mouse, pero nos encontramos con el problema de que nos falta el eje Z, ya que Processing no permite imprimir la posición en ese eje, solo en los ejes X e Y. 

25/10/2020 - Se entregó el informe de avance.  
  
12/11/2020 - Se discutió el tema del presupuesto y se levantó el servidor web usando Spring Boot. Se discutieron diferentes problemas a la hora de levantar y se creó la base de datos.  
  
25/11/2020 - Se puso en funcionamiento el cliente web y se conectó con la base de datos de manera correcta, falta cargar los datos del Processing, cargar datos random para los valores que arrojaría el MPU6050 y exportar a Excel.