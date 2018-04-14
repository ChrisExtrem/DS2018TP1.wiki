Welcome to the DS2018 wiki!
Documentacion Proyecto Diseño de Sistemas 2018
Trabajo Practico Nro 1

Version 1.0
Patron: MVP

Version 2.0
Patron MVC

Version 3.0(Version Actual)
Patron Ninguno
Paradigma de Programacion: Programacion Orientada a Eventos
Lenguaje: java

Disposicion Futura del Proyecto:
Se Dividira en 2 Paquetes Principales 'Modelo' y 'Vista'
Modelo: Contendra todos los modelos relacionados con los Objetos/Clases Abstraidas del Problema Planteado(Tienda), y el almacenamiento de estas en una Objeto 'Persistencia'. La Clase(Empresa) que manejara la Logica del negocio tambien sera almancenada aqui.
Vista: Contendra las Vistas y su correspondiente 'AdministradorDeVentanas'

Persistencia: Clase con Atributos y funciones staticas, asegurando una unica existencia de la DB y la no necesidad de instanciar esta.
Metodos:
Public static <Clase> buscar<Clase> (<parametroIndicado>) : Busca una instancia especifica del Objeto indicado que corresponda con el parametro dado. Probablemente en la lista de objetos apropiada  y devulve ese objeto como tal.

AdministradorDeVentanas(Administrador): Clase con atributos y funciones estaticas, capas de instanciar las Ventanas.

Empresa: Contien toda la logica del negocio. es la parte de un sistema que se encarga de codificar las reglas de negocio del mundo real que determinan cómo la información puede ser creada, mostrada y cambiada. el procesamiento de los datos capturados como entrada y la posterior entrega de resultados al usuario por medio de la interfaz, es conocido como la Lógica de Negocio.

