# Manejo de datos
_El objetivo es tener librerías que me permitan descargar archivos rápidos de forma automática_

## Libreria os:
### Función implementada --> _os.path.join("D:/","AprendiendoTensorFlow","datasets", "housing")_ 
me sirvió para utilizar los paths de manera fácil, en ultimas el unía solo los diferentes nombres que se les pasan.

## Libreria tarfile:
### Función implementada --> _housing_tgz = tarfile.open(tgz_path)_
### Función implementada --> _housing_tgz.extractall(path=housing_path)_
### Función implementada --> _housing_tgz.close()_
donde _tgz_path = os.path.join(housing_path, "housing.tgz")_, entonces lo que me ayudaba era abrir el archivo y descomprimirlo y 
