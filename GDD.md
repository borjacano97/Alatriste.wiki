# Cuidado Capitan
Desarrollado por:
* Borja Cano Álvarez
* Jesús Fernández Cobos
Para la asignatura de Videojuegos en la Universidad Complutense de Madrid
# Tabla de contenido
[Tabla de contenido	1](#_Toc94556277)

[Descripción formal	3](#_Toc94556278)

[Introducción	3](#_Toc94556279)

[Clasificación	3](#_Toc94556280)

[Objetivo	3](#_Toc94556281)

[Contexto de uso	3](#_Toc94556282)

[Temática	3](#_Toc94556283)

[Narrativa	3](#_Toc94556284)

[Mecánicas	4](#_Toc94556285)

[Dinámicas	4](#_Toc94556286)

[Descripción de Sesión de Juego	4](#_Toc94556287)

[Contenido del juego	5](#_Toc94556288)

[Personajes	5](#_Toc94556289)

[Lugares	7](#_Toc94556290)

[Ruta	8](#_Toc94556291)

[Otros elementos	8](#_Toc94556292)

[Móvil	8](#_Toc94556293)

[Íñigo	9](#_Toc94556294)

[Referencias	9](#_Toc94556295)

[Narrativa	9](#_Toc94556296)

[Recursos	9](#_Toc94556297)

[Personajes	9](#_Toc94556298)

[Fondos	9](#_Toc94556299)

[Iconos	10](#_Toc94556300)

[Guía de Desarrollo	11](#_Toc94556301)

[Escenas	11](#_Toc94556302)

[Mapa	11](#_Toc94556303)

[Móvil	11](#_Toc94556304)

[Twitter	11](#_Toc94556305)

[Bestiario	11](#_Toc94556306)

[Escenas de conversación	11](#_Toc94556307)

[Ruta	15](#_Toc94556308)

[Paradas	15](#_Toc94556309)

[Ruta detallada	16](#_Toc94556310)

![](Aspose.Words.f594efc1-40c5-48dd-b712-791ecad01029.007.png)[	16](#_Toc94556311)




# Descripción formal
## Introducción
Este se trata de un juego desarrollado con fines académicos, para el estudio de la materia de videojuegos serios. 

Para la realización de este videojuego se ha utilizado como inspiración el mapa temático creado por la Comunidad de Madrid en honor al 25 aniversario del estreno de la saga de novelas de *Las Aventuras del Capitán Alatriste*, de Arturo Pérez-Reverte, en el cual se señalan ubicaciones de la villa de Madrid en las cuales transcurren los eventos de las novelas.

Para el desarrollo de la aplicación se ha utilizado el *uAdventure*, un paquete para Unity desarrollado por *e-UCM*, el grupo de *e-learning* de la UCM.
## Clasificación

|Género|Rol|
| :- | :- |
|Tipo de juego|Juego Serio Geoposicionado|
|Clasificación por edades|Todos los públicos|
|Público objetivo|Todos los públicos|
|Plataforma|Android|

## Objetivo
El objetivo de este proyecto es el desarrollo de un juego serio cuya función es **servir de guía turística** por una **ruta temática** de la ciudad de Madrid, utilizando como apoyo la narrativa de las novelas de *Las Aventuras del Capitán Alatriste*.
## Contexto de uso
El juego está pensado para ser usado por un usuario.

Puede ser usado en entornos académicos, tales como excursiones, así como en entornos no académicos, tales como visitas turísticas.

El juego se trata de un juego autoguiado, es decir, es el propio juego el que te instruye de a dónde y por qué ir, sin necesidad de monitor o guía externo.

El juego proporciona una ruta recomendada única, aunque no es obligatoria, siempre se mostrará, además de la ruta actual, una flecha que apunte al destino, independientemente de la ruta que se esté tomando.
## Temática
La temática se apoya en el mundo novelístico de *Las aventuras del Capitán Alatriste* creando una narrativa propia.

Además, también cuenta con elementos fantásticos, como el medio por los que el usuario es capaz de entrar en *el mundo de los libros*.
## ` `Narrativa	
Pérez-Reverte (autor de las novelas del Capitán Alatriste) anuncia por Twitter que por algún motivo el final de los manuscritos originales ha cambiado. En ellos Malatesta conseguía tender una emboscada al capitán. Pérez-Reverte pide ayuda a los lectores para que avisen al capitán, para ello se ha desarrollado una aplicación que permite visualizar el mundo literario a través del móvil.

El jugador se adentra en el mundo del libro, donde se encuentra con personajes del libro los cuales le guían para encontrar al capitán.

Una vez dentro del mundo del libro el jugador se encuentra con diferentes personajes de las novelas los cuales le guían a diferentes localizaciones de la villa de Madrid en la búsqueda del Capitán.
## Mecánicas
- Geoposicionamiento: El usuario se debe mover en el mundo real para moverse por el mapa del juego.
- Toques: El usuario interactuará con los elementos de la pantalla mediante toques.
- Diario: El jugador desbloqueará entradas en su diario del móvil a medida que conozca personajes y visite lugares, con información de estos.
- Íñigo: El jugador puede preguntar a Íñigo en cualquier momento a dónde van y a quién van a conocer
- Área de juego: Si el jugador abandona la zona destinada para la ejecución del juego, se le avisará de que vuelva.
## Dinámicas
- Conocer a los personajes.
- Descubrir localizaciones.
## Descripción de Sesión de Juego
El jugador debe encontrarse en la Puerta del Sol de Madrid.

Se inicia la ejecución del juego.

El juego informa al jugador de que le ha llegado una notificación de Twitter al móvil.

Cuando el jugador se mete a la aplicación de Twitter ve que Pérez-Reverte ha subido un tweet en el que pide ayuda. Además, en el tweet hay un enlace para descargarse una aplicación.

Cuando el jugador pulsa en el enlace “se le descarga” la aplicación la cual cuando se ejecuta permite al jugador meterse en el mundo de los libros.

Cuando el jugador se mete al mundo de los libros encuentra que sale un personaje.

Cuando el jugador pulsa el personaje se inicia una conversación con él.

En la conversación el jugador le pregunta al personaje (Mendo el Toscano) por el paradero del capitán, éste lo redirige a la Plaza Mayor ya que ahí vio al ahijado del Capitán.

El jugador se dirige andando a la Plaza Mayor, entrando por la calle Mayor.

En la Plaza Mayor el jugador se encuentra con Íñigo Balboa este decide acompañarlo para encontrar al Capitán.

El jugador baja por la Cava de San Miguel y la calle Cuchilleros, hasta la calle de la Cava Baja desde la cual se accede a la calle San Bruno, dónde, con Íñigo, donde se encuentra con La Taberna del Turco.

Ahí hablan con La Lebrijana, quien les dice que el Capitán se fue con Quevedo al Mentidero de San Miguel.

El jugador se dirige al Mentidero de San Felipe subiendo por la calle de Toledo, hasta la plaza Mayor, por donde sale por la calle de la Sal en dirección a la Calle Mayor.

Ahí se encuentran con Quevedo, quien les informa que el capitán fue apresado por Saldana, por lo que se dirigen a la antigua Cárcel de la Corte.

El jugador sube por la calle de Esparteros hasta llegar a la antigua Cárcel de la Corte.

Cuando el jugador llega a la Cárcel de la Corte Saldana le informa al jugador que el Capitán ha escapado a la Iglesia de San Ginés.

El jugador vuelve a entrar a la Plaza Mayor por la puerta de la Calle Zaragoza y sale por la puerta de la Calle 7 de Julio, donde cruza la calle Mayor hasta entrar a la calle Borladores, donde avanzará hasta encontrarse con la Plazuela de San Ginés, donde, tras atravesar el Pasadizo de San Ginés, saldrán a la calle de Arenales, alcanzando la puerta de la Parroquia de San Ginés.

Cuando el jugador llegue a San Ginés se encontrará con el Dómine, éste les informará que el Marqués de Guadalmedina tomó al Capitán y se dirigieron al Palacio Real para intentar exculparlo.

El jugador se dirige al Palacio Real por la calle Arenales, después por la Calle Carlos III, mientras bordea el Teatro Real, para cruzar la Plaza de Oriente hasta al Palacio Real

Una vez en el Palacio Real, se le informa al jugador que el Capitán fue al antiguo Corral del Príncipe.

El Jugador se dirige a la calle de Santiago, siguiendo por la calle de los Señores de Luzón, la cual desemboca en la calle Mayor a la altura de la Plaza de la Villa.

El jugador continúa por la Calle Mayor, hasta llegar a la Puerta del Sol, donde tomará la calle de Espoz y Mina hasta llegar a la plazuela de la Cruz, donde tomará el callejón de Álvarez Gato hasta llegar a la Plaza de Santa Ana.

Cuando el jugador cruce la Plaza de Santa Ana llegará al antiguo corral del Príncipe, actual Teatro Español.

Cuando el jugador llega al Corral del Príncipe se encuentra al capitán, al que avisa de la emboscada.

El Capitán pide ayuda, evitando la embocada. Terminando así el juego.
## Contenido del juego
### Personajes
A continuación, se presenta una lista de los personajes con los que el jugador se encontrará, en orden, durante el juego.
#### *Mendo el Toscano*
Es el primer personaje con el que se encuentra el jugador. Se encuentra en medio de la Puerta del Sol.

Éste le dice que ha visto al ahijado del Capitán en la Plaza Mayor, aconsejando al jugador que se dirija hacia allá para encontrarse con él. 
#### *Íñigo Balboa*
Se encuentra en medio de la Plaza Mayor. 

Este personaje hará de acompañante al jugador durante el resto del juego. Le hará de enlace entre el jugador y la gente que vaya conociendo. El jugador podrá preguntarle en cualquier momento, durante la escena de Mapa, hacia dónde se dirigen y a quién va a ver en el sitio al que van.
#### *Caridad la Lerbrijana*
Se encuentra en la Taberna del Turco (c. San Bruno, 3).

Íñigo le preguntará a éste personaje dónde se encuentra el Capitan, a lo cual contestará que se encuentra en el Mentidero de San Felipe, acompañado de Don Francisco de Quevedo.
#### *Francisco de Quevedo*
Se encuentra en el mentidero de San Felipe (c. Mayor, 1)

Íñigo le preguntará a éste dónde se encuentra el Capitán, a lo cual contestará que Saldaña lo tomó preso hace poco, por lo que nos manda a la Cárcel de la Corte.
#### *Alguacil Saldaña*
Se encuentra en la Cárcel de la Corte (Plaza de la Provincia, 3).

Íñigo le rogará que por favor libere a su amo, a lo que responderá que su amo se ha escapado y acogido a sagrado en la Parroquia de San Ginés.
#### *Dómine Pérez*
Se encuentra en la Parroquia de San Ginés (c. del Arenal, 13)

Íñigo se sorprenderá al ver al dómine en una parroquia que no le correspondo, a lo cual éste contestará que vino llamado por un monaguillo en nombre del Capitán para que le asistiera. El Dómine habría avisado al Conde de Guadalmedina para que viniera en auxilio del Capitán.

El dómine informa a Íñigo y al jugador, que tanto el Capitán como el Conde se fueran al Alcázar Real.
#### *El Conde de Guadalmedina*
Se encuentra en el Palacio Real (c. Bailén, 4)

Íñigo le preguntará al Cónde qué ha pasado con su amo, a lo que éste le contestará que ha intercedido por él y le ha conseguido la libertad.

Íñigo, tras agradecer esto al Conde, le preguntará si sabe dónde está el Capitan. El conde contestará que marchó con unos supuestos amigos al corral del Príncipe.
#### *Diego Alatriste*
Se encuentra en el Teatro Español (c. del Príncipe, 25)

Al llegar al teatro el Capitán se sorprende de ver a Íñigo ahí, y además con una persona a la que no conoce. Tras explicarle al capitán que corre peligro, decide confiar en el jugador, preparándose para la emboscada.
### Lugares
Estos son los lugares de interés por los que el jugador pasará. La mayoría de estos lugares son mencionados directamente por los personajes del juego, aunque hay algunos que aparecerán en la pantalla del jugador cuando se pase en frente de ellos.
#### *Puerta del Sol*
Este lugar no se menciona explícitamente, tampoco cuenta como coleccionable.

Lo hemos elegido punto de inicio de la ruta por su proximidad al centro de Madrid, y se excelente comunicación.
#### *Plaza Mayor*
Mencionado por El Toscano, ahí encontramos a Íñigo.

Por este lugar se cruzará hasta en 3 ocasiones durante el recorrido del juego, aunque cade vez por distinto lugar.
#### *Mercado de San Miguel*
Lugar opcional, ahí no se encuentra a nadie, simplemente se le mostrará como lugar interesante al jugador.
#### *Taberna del Truco (Calle San Bruno)*
Mencionado por Íñigo, ahí encontraremos a Caridad la Lebrijana.

De camino a esta taberna, recorreremos calles llenas de ellas, metiendo en el ambiente al jugador.
#### *Congregación de San Isidro*
Lugar opcional,

Está en frente de lo que debería haber sido la Taberna del Turco. Es la parroquia a la que habría pertenecido el Dómine Pérez 
#### *Mentidero de San Felipe*
Mencionado por La Lebrijana, ahí encontraremos a Francisco de Quevedo.

El lugar hoy en día no existe, en su lugar hay otro edificio. En el edificio hay una placa que conmemora el lugar.
#### *Cárcel de la Corte*
Mencionado por Quevedo, ahí encontraremos a Saldaña.

Es la actual Ministerio de Asuntos Exteriores.
#### *Parroquia de San Ginés*
Mencionado por Saldaña, ahí encontraremos al Dómine Pérez.

De camino a esta localización pasaremos por la Plazuela y el Pasadizo de San Ginés, dos lugares emblemáticos de la época, además de la chocolatería de San Ginés.
#### *Alcázar Real*
Mencionado por el Dómine Pérez, ahí encontraremos al Conde de Guadalmedina.

Aunque el Alcázar Real ya no existe, por un incendio, en su lugar se construyó, el actual Palacio Real.

El recorrido hasta esta localización pasa por la Plaza de Oriente, en donde se encuentra en el centro una estatua de Felipe IV, quien es el rey en las novelas del Capitán Alatriste.
#### *Plaza de la Vila*
Lugar opcional, en la época del juego era uno de los centros de reunión y trabajo de los ciudadanos de Madrid.
#### *Corral de la Cruz*
Lugar opcional, corral de comedias de suma importancia en la época, se estrenó a la vez que el corral del Príncipe, aunque con peor suerte, ya que éste no existe hoy. En el se estrenaron obras de importantes dramaturgos de la época, entre ellos Quevedo.
#### *Corral del Príncipe*
Final del recorrido.

Nos dirigimos aquí porque nos lo menciona el Conde de Guadalmedina, aquí es donde encontraremos al Capitán, conseguimos avisarle y así lograr el objetivo del juego.
## Ruta
La ruta elegida se puede ver con mayor comodidad en Google Maps en éste [enlace](https://www.google.es/maps/dir/Puerta+del+Sol,+Madrid/Plaza+Mayor,+Madrid/C.+de+San+Bruno,+3,+28005+Madrid/C.+Mayor,+1,+28013+Madrid/Ministerio+de+Asuntos+Exteriores,+Uni%C3%B3n+Europea+y+Cooperaci%C3%B3n/Parroquia+de+San+Gin%C3%A9s/40.4183728,-3.7128474/Teatro+Espa%C3%B1ol/@40.4163336,-3.707639,17.75z/data=!4m80!4m79!1m5!1m1!1s0xd422880a07d7dc7:0x694aee57da1dc679!2m2!1d-3.7035285!2d40.4169473!1m10!1m1!1s0xd42287ed85fe0d9:0xd202c4f0d67625e8!2m2!1d-3.707023!2d40.4156181!3m4!1m2!1d-3.7087282!2d40.4158006!3s0xd4228792fa88359:0xbf3fc6ae673e4f75!1m10!1m1!1s0xd422878aae41edf:0x72ee7df628ac2e28!2m2!1d-3.7080736!2d40.412861!3m4!1m2!1d-3.7064647!2d40.4157307!3s0xd42287ee428ce21:0x8286b7eeac4e5bf0!1m5!1m1!1s0xd42287e4306d3bb:0x94dfc177c3b57afa!2m2!1d-3.7052398!2d40.4164189!1m15!1m1!1s0xb472d88fffffffef:0x2fba40bf5a9d0eac!2m2!1d-3.7060056!2d40.4146688!3m4!1m2!1d-3.7075151!2d40.4166281!3s0xd42287eb61d70a3:0xf5c5addfb90815f7!3m4!1m2!1d-3.7067342!2d40.4169221!3s0xd42287ebd84ad3b:0xbb17096e65929ac5!1m5!1m1!1s0xd42287eba28c6c3:0x9728651b7342882e!2m2!1d-3.7070675!2d40.4172532!1m15!3m4!1m2!1d-3.7105703!2d40.4159443!3s0xd422879a7d14057:0x2df3aefa4a8f9c09!3m4!1m2!1d-3.7022853!2d40.4155363!3s0xd42288087f40127:0x227d754fd3a78423!3m4!1m2!1d-3.7015917!2d40.4150942!3s0xd4228806725aed9:0x7a8e66be938c8a86!1m5!1m1!1s0xd422881ad000ce9:0x109f2a7e6cc425a3!2m2!1d-3.7001853!2d40.4149459!3e2).

También se puede encontrar en el Anexo II.

![](Aspose.Words.f594efc1-40c5-48dd-b712-791ecad01029.008.png)

La ruta elegida tiene una longitud de 4.4km y una duración aproximada de una hora.

Durante todo el trayecto se evita el solapamiento de rutas, siendo el mayor solapamiento de unos 200m.

## Otros elementos
### Móvil
El jugador dispone de un teléfono móvil virtual, utilizado por la narrativa como medio para que el usuario pueda comunicarse con los personajes del libro.

Además, el móvil dispone de una “app” que hace las veces de bestiario. Listando tanto los personajes como los lugares de interés que el jugador se encuentra. El jugador puede visitar esta app en cualquier momento mientras se esté en la escena Mapa.
### Íñigo
Sirve de guía y ayuda al jugador durante el juego. El usuario puede preguntar a Íñigo a dónde van y a quién esperan ver ahí.

Esto es de vital importancia porque el jugador puede olvidarse de a dónde van o por qué van durante los trayectos, sobre todo los más largos.
# Referencias
## Narrativa
- Novelas de Las aventuras del Capitán Alatriste: <https://es.wikipedia.org/wiki/El_capit%C3%A1n_Alatriste> 
- Mapa temático: <https://www.esmadrid.com/sites/default/files/mapa_cultural_ilustrado_el_madrid_de_alatriste.pdf> 
## Recursos
### Personajes
- Web de Pérez Reverte: <https://www.perezreverte.com/capitan-alatriste/personajes/> 
### Fondos
- Puerta del Sol: <https://www.pasionpormadrid.com/2015/01/el-madrid-del-capitan-alatriste-y-de.html> 
- Plaza Mayor: <https://www.madridesnoticia.es/2021/09/el-capitan-alatriste-turismo-madrid/> 
- Mercado de San Miguel: <https://www.todocoleccion.net/arte-grabados/grabado-madrid-antiguo-mercado-san-miguel-ano-1873~x22323153> 
- Taberna del Turco: <https://es.wikipedia.org/wiki/Taberna#/media/Archivo:Wilhelm_Gail_Picadores_in_einer_spanischen_Taverne_1842.jpg> 
- Congregación de San Isidro: <http://manuelblasdos.blogspot.com/2012/02/colegiata-de-san-isidro-el-real-la.html> 
- Mentidero de San Felipe: <https://adarve5.blogspot.com/2020/02/las-gradas-de-san-felipe-el-real-el.html> 
- Cárcel de la Corte: <https://commons.wikimedia.org/wiki/File:Antigua_Carcel_de_Corte.jpg> 	
- Parroquia de San Ginés: <https://callejeartemadrid.com/2016/07/25/el-arrabal-de-san-gines-de-arles/> 
- Real Alcázar de Madrid: <https://www.nuevatribuna.es/articulo/cultura---ocio/palacioreal-madrid-joya-espanola-historia-palacio/20200720203018177396.html> 
- Plaza de la Villa: <https://www.entredosamores.es/madrid%20antiguo/madridantiguo1.html>
- Corral de la Cruz: <https://es.wikipedia.org/wiki/Teatro_de_la_Cruz>
- Corral del Príncipe: <http://www.cervantesvirtual.com/portales/antonio_de_solis/imagenes_lugares/imagen/imagenes_lugares_13-madrid_dibujo_del_corral_del_principe_en_1760/>
## Iconos
- Flecha atrás: <https://flyclipart.com/png-flecha-png-image-flecha-png-768105>
- Twitter: <https://www.stickpng.com/es/img/iconos-logotipos-emojis/companias-technologicas/logo-twitter> 
- Lupa: <https://www.pngegg.com/es/png-nnryv> 
- Icono APK: <https://www.pinterest.es/pin/553028029217625367/> 
- Fondo Móvil: <https://dailysteals.com/samsung-galaxy-s21-5g-g996u-256gb-gsm-cdma-unlocked-android-smartphone-usa-version-phantom-black/> 

ANEXO I
# Guía de Desarrollo
## Escenas
### Mapa
Escena principal. Es esta escena se muestra un plano de la ciudad de Madrid y en medio un avatar representando la posición del jugador.

Entre los elementos que se pueden ver en esta escena se encuentra una flecha de guía (señalando en la dirección del siguiente destino). Además, también se renderiza en el mapa una ruta sugerida para llegar al siguiente punto.

En esta escena también se mostrarán miniaturas de los personajes los cuales aparecen cuando el jugador se acerque a ellos.

Cuando el jugador de encuentre a unos de los puntos definidos en la [ruta](#_Ruta) (siguiendo el orden definido en la misma), la se iniciará la [escena de conversación](#_Escenas_de_conversación)* correspondiente. La relación escena-localización, viene definida al compartir ambos el mismo nombre en el presente documento.
### Móvil
Escena en la que aparece un móvil como interfaz a otras escenas.

Estas otras escenas son:

- [Twitter](#_Twitter)
- [Bestiario](#_Bestiario)

A esta escena se accede al pulsar el botón de móvil desde la escena [Mapa](#_Mapa).
### Twitter
Escena en la que se muestra un falso Tweet de Pérez-Reverte con un enlace para descargar una falsa aplicación mágica que permite adentrarse en el mundo de los libros.

El usuario es guiado para que se descargue la aplicación.
### Bestiario
Escena en la que se muestra una colección de personajes y lugares con su información, los cuales se irán desbloqueando a medida que los vayamos conociendo en el juego.
### Escenas de conversación
Estas son un conjunto de escenas las cuales contienen una conversación. Las aglutinamos juntas ya que todas presentan el mismo patrón: 

Una conversación con uno o dos personajes en un fondo determinado.
#### *Puerta del Sol*
Personaje: Mendo el Toscano.

Fondo: Antigua Puerta del Sol.

Conversación:

Jugador: A los buenos días. ¿No conocerá su merced al Capitán Alatriste?

Mendo: ¿Y quién pregunta?

Jugador: Un viejo amigo suyo. Lo estoy buscando para avisarle de una nueva urgente.

Mendo: Al capitán llevo días sin verlo.

No obstante, viniendo para acá me crucé con el golfillo que tiene por ahijado.

Estaba en la Plaza Mayor haciendo recados.

Jugador: De acuerdo, mil gracias, vaya con Dios.
#### *Plaza Mayor*
Personaje: Íñigo Balboa

Fondo: Antigua Plaza Mayor de Madrid

Conversación:

Jugador: A la buena de Dios, me contaron que podía encontrarte aquí. Estoy buscando al Capitán Alatriste

Íñigo: ¿Qué menesteres traes para con él?

Jugador: Soy un viejo conocido suyo. Vengo a avisarle de una emboscada.

Íñigo: ¡Pardiez! ¿es eso cierto?

Player: Por Dios nuestro señor lo juro.

Íñigo: Siendo así, la última vez que lo vi estaba almorzando en la taberna del turco con la Lebrijana. Vayamos ahí.
#### *Taberna del Turco*
Personajes: Íñigo Balboa y Caridad la Lebrijana

Fondo: Taberna típica del s. XVII

Conversación:

Íñigo: Aquí debería de estar…

Íñigo: Pues parece que no se encuentra aquí.

Íñigo: Preguntemos a Caridad.

Íñigo: Disculpa Caridad ¿dónde se encuentra el capitán?

Íñigo: Tenemos un mensaje urgente para él

Caridad: ¡uy, por Dios! ¿Qué me cuentas chiquillo?

Caridad: Vino Don Quevedo, una vez acabado el almuerzo, y marcharon al mentidero de San Felipe.

Íñigo: Entendido, muchas gracias, Caridad, nos vamos.
#### *Mentidero de San Felipe*
Personajes: Íñigo Balboa y Francisco de Quevedo

Fondo: Antiguo Mentidero de San Felipe

Conversación:

Íñigo: Por Dios Cristo nuestro señor, Don Quevedo, ¿dónde se encuentra mi señor?

Quevedo: Llegó el malnacido de Saldaña y se lo llevó arrestado a la cárcel de la Corte.

Quevedo: No sé qué habrá hecho ahora.

Íñigo: Esto no me gusta nada...

Íñigo: Muchas gracias, Don Quevedo, marchamos en su búsqueda
#### *Cárcel de la Corte*
Personajes: Íñigo Balboa y Martín Saldaña

Fondo: Antigua cárcel de la Corte

Conversación: 

Íñigo: Saldaña, por cristo nuestro señor, no sé qué habrá hecho mi señor, pero sea piadoso con él, al menos en honor a su vieja amistad.

Saldaña: No pierdas los estribos Íñigo, tu amo consiguió *zafarse* *de alguna forma* y acogerse a sagrado.

Saldaña: La última vez que lo vi fue en la parroquia de San Gines.

Íñigo: Dios se lo pague don Saldaña.

Saldaña: Sí, aunque antes de que me pague él, no rechazaría un vino de parte de tu amo.

Íñigo: Se lo haré saber.
#### *Parroquia de San Ginés*
Personajes: Íñigo Balboa y el Dómine Pérez

Fondo:  Parroquia de San Ginés

Conversación:

Íñigo: Padre ¿qué hace aquí? Esta no es su parroquia. vengo buscando a mi amo, me dijeron que estaba aquí.

Dómine: Un monaguillo de esta parroquia mandado por tu amo me aviso. Así que yo mandé avisar al Conde de Guadalmedina, el cual ha acudido en su ayuda.

Dómine: Marcharon al Alcázar Real.

Íñigo: Muchas gracias Dómine, Dios se lo pague.

Dómine: Id con Dios.
#### *Alcázar Real*
Personajes: Íñigo Balboa y el Conde de Guadalmedina.

Fondo: Antiguo Alcázar Real.

Conversación:

Íñigo: Disculpe buen señor, el Dómine Pérez me dijo que su merced guardó a mi amo, el Capitán.

Conde: Entiendo que tú eres el golfillo que Diego tiene por ahijado.

Conde: No te preocupes joven, intercedí por tu amo ante las autoridades y les expliqué que Diego estaba trabajando bajo mis órdenes. Órdenes que como grande de España velaban por el bien del imperio de nuestro buen rey Felipe IV.

Íñigo: Mil gracias, mi señor, tanto el Capitán como yo mismo estamos en deuda con su merced.

Íñigo: No obstante, vengo en búsqueda de mi señor por un tema de extrema urgencia.

Íñigo: No lo encuentro por aquí, ¿sabría usted decirme dónde se encuentra?

Conde: Cuando salimos de palacio nos encontramos con unos hombres que decían ser amigos de tu amo, un tal Licenciado Calzas y un tal Fadrique.

Conde: Hablaron de que iban a ver una representación, creo que dijeron que en el Corral del Príncipe.

Íñigo: Dios se lo pague, señor mío.
#### *Corral del Príncipe*
Personajes: Íñigo Balboa y Diego Alatriste.

Fondo: Antiguo Corral Del Príncipe.

Conversación:

Alatriste: ¡Íñigo! ¿qué haces aquí?

Íñigo: Le veníamos buscando, este conocido suyo dice tener información urgente sobre una emboscada

Alatriste: ¿Conocido? No recuerdo su cara

Jugador: Créame Don Diego, tengo información certera que un contrario suyo, alto de la iglesia, creo que sepa a quién me refiero, le ha tendido una cobarde emboscada.

Alatriste: hmmm ...

Alatriste: Íñigo, ve a dar aviso a Don Quevedo, que debería de estar de camino aquí. Además, ve a buscar a Saldaña, es posible que necesitemos la autoridad por una vez.

Alatriste: Y a ti, date por invitado a compartir unos tragos en la Taberna del Turco.

\*\* Con esto debería de haberse arreglado el manuscrito\*\*
## Ruta
La ruta comienza en la Puerta del Sol. A partir de ahí se seguirá la siguiente ruta:

1. Puerta del Sol
1. Plaza Mayor
1. Taberna del Turco
1. Mentidero de San Felipe
1. Cárcel de la Corte
1. Parroquia de San Ginés
1. Alcázar Real
1. Corral del Príncipe
## Paradas

|**Parada**|**Ubicación**|**Dirección (aproximada)**|
| :- | :- | :- |
|Puerta del Sol|40.416895, -3.703694|Puerta del Sol, S/N|
|Plaza Mayor|40.415469, -3.707166|Plaza Mayor, S/N|
|Taberna del Turco|40.412934, -3.708015|Calle San Bruno, 3|
|Mentidero de San Felipe|40.416543, -3.704894|Calle Mayor, 4|
|Cárcel de la Corte|40.414800, -3.706022|Pl. de la Provincia, 3|
|Parroquia de San Ginés|40.417318, -3.706835|Calle del Arenal, 13|
|Alcázar Real|40.418419, -3.713275|Calle de Bailén, 4|
|Corral del Príncipe|40.414887, -3.700260|Calle del Príncipe, 25|
###


Anexo II
# Ruta detallada
A continuación, se presenta un archivo PDF incrustado con los pasos detallados de la ruta diseñada para ser seguida por el usuario.
### ![](Aspose.Words.f594efc1-40c5-48dd-b712-791ecad01029.007.png)
Borja Cano Álvarez	Página 16** de 16**	Jesús Fernández Cobos
