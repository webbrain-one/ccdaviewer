

# Visor C-CDA para iOS

[![license](https://img.shields.io/github/license/mashape/apistatus.svg?maxAge=2592000)](https://raw.githubusercontent.com/alexandern/ccdaviewer/master/LICENSE)

El visor de C-CDA es una aplicación para iOS que permite visualizar documentos C-CDA en iPhone o iPad, desarrollada como parte del Desafío de Herramientas de Representación de C-CDA - HL7.
---

El visor C-CDA para iOS es una aplicación nativa escrita en
Objective-C.  Consiste en dos proyectos: un analizador de C-CDA y
un visor.
El analizador extrae lo que considera “necesario” de
secciones específicas y mapea la información a objetos más
sencillos para que el visor los muestre.

## Cómo ejecutarlo
1. Asegúrate de instalar Carthage. Consulta https://github.com/Carthage/Carthage
2. git clone este repositorio
3. cd ccdaviewer
4. ejecuta _carthage update_
5. Abre XCode y luego compila

## Capturas de pantalla
![Captura de pantalla](https://github.com/alexandern/ccdaviewer/blob/master/screenshots/screenshots.png "Captura de pantalla")
                        
## Ver también
 * [Demo en vivo proporcionada por appetize.io](https://appetize.io/embed/ub13ea2zkuemdb0gg115u5kv78?device=iphone5s&scale=100&autoplay=false&orientation=portrait&deviceColor=white)

 * [Desafío de Herramientas de Representación de C-CDA](http://www.hl7.org/events/toolingchallenge.cfm)
