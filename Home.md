# Intermediate Project #1

Se implementó una solución IoT para la monitorización de temperatura y generación de alertas tempranas
en recitos cerrados utilizando la plataforma Raspberry Pi 3, el sensor digital de temperatura DS18B20, un
actuador LED y una interface web local.

## Características
[[https://raw.githubusercontent.com/juandavidpalomino/IoTProject1/master/public_html/docs/doc1.png|alt=octocat]]
Este proyecto permite las siguientes capacidades:
* Monitorear la temperatura actual del sensor
* Llevar registro histórico de las temperaturas
* Alertar al sobrepasar una temperatura límite
* Encender y suspender el monitoreo
* Reiniciar el registro de datos
* Modificar el límite de temperatura para la alarma
* Descartar la alerta por temperatura
* Ver una gráfica de la temperatura en las últimas 20 mediciones

Para su programación, se utilizó Node-Red, se creó un proceso recurrente al iniciar el sistema y se configuró el servidor para almacenar los archivos de la página web, y la administración en la dirección /admin. 

```bash
node-red-start
```


## Diagramas
Realizamos los siguientes diagramas para la realización del proyecto:

Diagrama de comunicación entre componentes del sistema IoT:
[[https://raw.githubusercontent.com/juandavidpalomino/IoTProject1/master/public_html/docs/doc1.jpg|alt=octocat]]

Diagrama de circuitos:
[[https://raw.githubusercontent.com/juandavidpalomino/IoTProject1/master/public_html/docs/doc22.jpg|alt=octocat]]

Diagrama de bloques de Node-Red:
[[https://raw.githubusercontent.com/juandavidpalomino/IoTProject1/master/public_html/docs/doc3.png|alt=octocat]]

## Resultados
Al final de 
foobar.pluralize('word') # returns 'words'
foobar.pluralize('goose') # returns 'geese'
foobar.singularize('phenomena') # returns 'phenomenon'
```

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate.

## License
[MIT](https://choosealicense.com/licenses/mit/)