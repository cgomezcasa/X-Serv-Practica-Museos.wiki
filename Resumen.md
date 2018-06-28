Welcome to the X-Serv-Practica-Museos wiki!

Primer día:
- Models.py: {museo, content_Usuario, configuracion, comentario}
Problemas con el campo de la fecha y la hora al entrar como superusuario, solucionado al ponerlo con el flag de que salte la fecha y hora del comentario automáticamente.

Segundo día(lo cual corresponde a varios días):
- xmlParser: incluido en views.py, difícil con el de clase por ello no usado. La obtención de cada parámetro ha costado en tanto que solo era capaz de imprimirte el primero al no tener en cuenta el error de que un museo no tenga justo ese atributo o alguno de los múltiples dados no sea recogido y se haya saltado al siguiente.

Tercer día:
- Inicio con las urls: primera decisión sobre la distinción de la página principal de la página de carga de los museos o no. Al final las he diferenciado.
- La página principal con todos sus museos o los más comentados con un máximo de 5.
- El correspondiente filtro de la página que en este caso es por accesibilidad.
- Además, he sacado más campos en el parser necesarios para alguna página como dirección, barrio y teléfono.

Cuarto día:
- Página de /museos con todos sus museos y su dirección lo que es para mí el campo, "NOMBRE-VIA".
- Página de /museos/id con cada museo y toda su información parseada, además de sus comentarios. Dificultad a la hora de sacar los comentarios de ese museo hasta ver bien como filtrar ese campo y como saber cuando no había para poder escribir una frase para ese caso.
- Inicio filtrado por distritos.

Quinto día:
- Filtrado por distritos.
- Página /about con la info del funcionamiento que está en revisión al seguir incluyendo urls más adelante.
- Inicio con las páginas de los usuarios. 

Sexto día:
- Usuario: modificación de museos/id, añado botón para seleccionar/deseleccionar el museo por un usuario. Lo trato como parejas de usuario y museo tanto para guardar como para borrar en la base de datos.
- Modificación de models.py para que se guarde la fecha en la que es seleccionado cada museo.
- Estructura de /usuario/xml(revisión al incluir templates).

Séptimo día:
- Guardamos los comentarios de un usuario en un museo.
- Contemplamos el caso de interfaz privada de cambio del css o título.
- Comienzo plantilla base.

Octavo día:
- Problemas con el paso a templates.

Noveno día:
- Trabajo con la plantilla base y el css.
- Error tras haber cambiado el models.py puesto que usuario no aparecía como ForeignKey(User).
- Consideraciones respecto a mayo: página principal y /usuario/xml, cambiadas. 
- En la página principal ahora recojo 3 situaciones:
  1. Los más seleccionados (máx. 5)
  2. Los más comentados si no hay ninguno seleccionado (máx 5)
  3. Mensaje explicando que no hay ninguno comentado ni seleccionado.
- Decido hacer un template general en el cual luego incluya los campos de cada página particular, tanto para xml como para json. 
  (Idea vista en Internet)

Décimo día: 
- En User modifico:
  1. Título teniendo en cuenta los diferentes casos de usuario que podemos tener (problemas para sacar el título).
  2. Número de páginas como botones que nos muestran los 5 museos que corresponden a esa página (problema al haberlo intentado como enlace y no como botón).

Undécimo día:
- HTML correspondientes a museos, página principal, user, xml, museos_id...
- Problemas con la plantilla y la hoja de estilos a la hora de organizar la información.

Duodécimo día:
- Botones con su correspondiente número de página: problemas para que apareciera el número correspondiente.
- Json para la página del usuario. (Idea stackoverflow)
- Xml para la página del usuario. (Idea stackoverflow)
- CSS dinámico: problemas con la localización de la carpeta de las imágenes.

Decimotercer día:
- Formulario css.
- Páginas html: about y error.
- Favicon.

Decimocuarto día:
- Vídeos de otros compañeros para organizar todo lo que decir en 3'.
- Registro de usuarios.
- Readme.
- Vídeos: problema para cuadrar los minutos(obligatoria).
- El principal problema la organización del contenido en la plantilla.

