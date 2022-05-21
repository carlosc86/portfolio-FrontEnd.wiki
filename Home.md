# Portfolio Personal (Front End)
Esta es la wiki de la parte de frontend del proyecto integrador de Argentina Programa, para ver la wiki del backend dirigeté al siguiente enlace https://github.com/carlosc86/portfolio-BackEnd/wiki/Pagina-principal .

## Objetivo
El objetivo del proyecto es crear un portfolio personal que muestre información acerca de la educacion recibida, las habilidades que poseo, las experiencias laborales, y los proyectos en los que colabore. Asi como tambien un poco de informacion personal, y como contactarme. Para este ultimo apartado, tambien se ha creado un formulario para que el visitante pueda dejar un comentario, alguna inquietud o simplement un saludo.
El propietario puede acceder, mediante "login", para editar el portfolio, y tambien para leer los mensajes dejados por los visitantes.

La idea es tambien mostrar las capacidades a la hora de programar una SPA, utilizando los conocimientos adquiridos durante el cursado del programa.

## Gestion de tiempo y metodologias agiles
El proyecto se ha gestionado con Projects de github, si bien no es el mejor gestor para metodologias agiles, permite que este integrado al repositorio, lo que ahorra tiempo a la hora de planificar las tareas.

Como fue gestionado el tiempo, tanto para el frontend como para el backend, puede verse en el siguiente enlace https://github.com/users/carlosc86/projects/4

## Prototipo
El prototipo del diseño se ha creado en Figma. Puede ser visitado utilizando el siguiente enlace:
* https://www.figma.com/file/50D0MUHYTfZov4pfg4UX40/Prototipo_Portfolio?node-id=0%3A1
![Prototipo_Portfolio](https://user-images.githubusercontent.com/94870800/163650888-4ce2106f-66e2-445b-8153-9a072cb45004.png)

## Tecnologias utilizadas en el Frontend
En el frontend se utilizó como framework de trabajo Angular, que combina programacion en Typescript (por ende Javascript), HTML y CSS.
Tambien se utilizó Bootstrap para la realizacion del diseño responsivo, para que la SPA fuera accedida tanto desde pc de escritorio o desde celulares u otros dispositivos.
Se uso la libreria momentjs para la adaptacion de algunos formatos de tiempo dentro del portfolio, ya que typescript utiliza un formato de representacion distinto al utilizado en Latinoamerica.

Para el deploy del frontend se ha utilizado la plataforma firebase de google, mas concretamente el hosting de dicha plataforma.

## Composicion del portfolio
El frontend se divide en cuatro secciones principales, mas una barra de navegagion y un footer que no aporta mucho a la informacion, pero si al diseño.
### Menu de navegacion
Aquí se encuentra el logo de Argentina programa, los links para la navegacion y los medios de contacto para la comunicacion con el responsable del portfolio. Ademas cuando este ultimo se ha autenticado, aqui se muestra un icono que lo informa.
### Seccion Inicio
Es un saludo al visitante, se podria considerar un banner que anima al visitante a seguir leyendo el portfolio.
### Seccion Acerca de
En esta seccion se brinda informacion sobre el dueño del portfolio y una foto. Ademas se muestran todos los estudio realizados y las habilidades que maneja (lenguajes de programacion, tecnologias, habilidades blandas, etc...)
### Seccion trabajos 
En esta seccion se muestran las experiencias laborales previas, asi como tambien colaboraciones en proyectos de terceros.
### Seccion contacto
En esta seccion se dispone un formulario para el envio de mensajes al dueño por parte de los visitantes. Cuando el propietario del portfolio esta logueado, en esta seccion es donde se muestran esos mensajes almacenados.
