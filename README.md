FDV_1.3_UnityPerforce

```
>> PRACTICA:   Unity Project 1.3 - UnityPerforce
>> COMPONENTE: XueMei Lin
>> GITHUB:     https://github.com/XueMei-L/FDV_1.3_Perforce.git
>> Versión:    1.0.0
```

# Proceso de la practica 1.3
### Crear una conexión al depósito FDV2526 en la ULL.

Como yo trabajo desde casa sobre el repositorio de la ULL, por lo tanto tengo que realizar una conexión de VPN.

![alt text](imgs/image.png)
   
Instala [P4V](https://www.perforce.com/downloads/helix-visual-client-p4v) para establecer una conexion al servidor
**ssl:mudv-vcs.iaas.ull.es:1666**

Relacionamos el espacio de trabajo FDV2526
![alt text](imgs/image-1.png)

### 2. Clonar un repositorio

Una vez que creamos el espacio de trabajo

![alt text](imgs/image-2.png)

Para clonar el repositorio FDV2526 pinchando pinchar **Get Latest** Así ya tiene el repositorio clonado.

![alt text](imgs/image-3.png)

Repositorio FDV2526 clonado:

![alt text](imgs/image-4.png)

### 3.Modificar el fichero presentacion.txt, agregando una frase que indique tu nombre y resuma tu experiencia en el programación de videojuegos 2D y 3D.
Para modificar el fichero presentacion.txt hay que pinchar **checkout** primero, y luego añadir contenido. (Como no hay el fichero presentacion.txt, creé uno)
![alt text](imgs/image-5.png)
![alt text](imgs/image-6.png)

actualizamos el repositorio, aparece el fichero presentacion.txt. Agregamos el fichero pinchando **add** y añadir un comentario de cambio.

![alt text](imgs/image-7.png)

por ultimo, hay que pinchar **submit** para subir

![alt text](imgs/image-8.png)



### 4. Crear un fichero nuevo, tu_nombre.txt y añádelo al proyecto.
Crear un fichero .txt en el local. En mi caso es **XueMei Lin. txt** para añadir al proyecto hay que ir a workspace encontrar el dicho fichero y pinchar **add** y **submit**
![alt text](imgs/image-9.png)
Así ya obtenemos el fichero subido.

### 5.Crear un proyecto Unity 3D básico y agregarlo al depot de la asignatura. Tu nombre debe ser prefijo.
Creamos un proyecto unity 3D, y ponemos en el directorio de FDV2526, creamos el proyecto con cosas basicas, y volvemos a pinchar **workspace**.
Configuramos el PV4 para no subir ficheros inecesarios.
![alt text](imgs/image-12.png)

Proyecto de Unity:

![alt text](imgs/image-13.png)

Para subir el proyecto entero, hay que hacer **gitFLS** y añadir **.gitignore**, en PV4 actualiza el **workspace** , hacemos **add** y **submit**

![alt text](imgs/image-10.png)
![alt text](imgs/image-11.png)

Revisamos el Depot, ya tenemos el proyecto subido.
![alt text](imgs/image-14.png)