# Portfolio Personal (Front End)
Esta es la wiki de la parte de frontend del proyecto integrador de Argentina Programa, para ver la wiki del backend dirígete al siguiente enlace https://github.com/carlosc86/portfolio-BackEnd/wiki .

## Objetivo
El objetivo del proyecto es crear un portfolio personal que muestre información acerca de la educación recibida, las habilidades que poseo, las experiencias laborales, y los proyectos en los que colaboré. Así como también un poco de información personal, y como contactarme. Para este último apartado, también se ha creado un formulario para que el visitante pueda dejar un comentario, alguna inquietud o simplemente un saludo.
El propietario puede acceder, mediante "login", para editar el portfolio, y también para leer los mensajes dejados por los visitantes.

La idea es además mostrar las capacidades a la hora de programar una SPA, utilizando los conocimientos adquiridos durante el cursado del programa.

## Gestion de tiempo y metodologías ágiles
El proyecto se ha gestionado con Projects de github, si bien no es el mejor gestor para metodologías ágiles, permite que esté integrado al repositorio, lo que ahorra tiempo a la hora de planificar las tareas.

Como fue gestionado el tiempo, tanto para el frontend como para el backend, puede verse en el siguiente enlace https://github.com/users/carlosc86/projects/4

## Prototipo
El prototipo del diseño se ha creado en Figma. Puede ser visitado utilizando el siguiente enlace:
* https://www.figma.com/file/50D0MUHYTfZov4pfg4UX40/Prototipo_Portfolio?node-id=0%3A1
![Prototipo_Portfolio](https://user-images.githubusercontent.com/94870800/163650888-4ce2106f-66e2-445b-8153-9a072cb45004.png)

## Tecnologías utilizadas en el Frontend
En el frontend se utilizó como framework de trabajo Angular, que combina programación en Typescript (por ende Javascript), HTML y CSS.
Tambien se utilizó Bootstrap para la realización del diseño responsivo, para que la SPA fuera accedida tanto desde pc de escritorio o desde celulares u otros dispositivos.
Se uso la librería momentjs para la adaptación de algunos formatos de tiempo dentro del portfolio, ya que typescript utiliza un formato de representacion distinto al utilizado en Latinoamérica.

Para el deploy del frontend se ha utilizado la plataforma firebase de google, mas concretamente el hosting de dicha plataforma.

## Composición del portfolio
El frontend se divide en cuatro secciones principales, mas una barra de navegación y un footer que no aporta mucho a la información mostrada, pero si al diseño.
### Menu de navegación
Aquí se encuentra el logo de Argentina programa, los links para la navegacion y los medios de contacto para la comunicacion con el responsable del portfolio. Ademas cuando este ultimo se ha autenticado, aqui se muestra un icono que lo informa.
### Sección Inicio
Es un saludo al visitante, se podria considerar un banner que anima al visitante a seguir leyendo el portfolio.
### Sección Acerca de
En esta sección se brinda información sobre el dueño del portfolio y una foto. Además se muestran todos los estudio realizados y las habilidades que maneja (lenguajes de programación, tecnologías, habilidades blandas, etc...)
### Sección trabajos 
En esta sección se muestran las experiencias laborales previas, así como también colaboraciones en proyectos de terceros.
### Sección contacto
En esta sección se dispone un formulario para el envio de mensajes al dueño por parte de los visitantes. Cuando el propietario del portfolio esta logueado, en esta sección es donde se muestran esos mensajes almacenados.

## Enlace
Puede visitar el frontend, haciendo clic en el siguiente enlace:

https://portfolio-carricondo.firebaseapp.com
