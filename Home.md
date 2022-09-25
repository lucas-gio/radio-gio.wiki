# How it works? Explanation about inner code and dependencies used.

## Navigation (com.arkivanov.decompose:decompose)
### Start
Al conocer más sobre kotlin y compose, y al haber pensado más funcionalidades que una simple pantalla, ví la necesidad de usar navegación. Mientras que en web es más sencillo, por hacerlo en el día a día, a nivel compose desktop no lo es tanto; investigar, implementar, y volver a pensar el código fué enrealidad un dolor de cabeza.

### Implementation
Elegí [Decompose](https://github.com/arkivanov/Decompose) por ser la única opción disponible y que tiene en mente aplicaciones de escritorio y android. De esta forma puedo avanzar a una implementación en móviles en el futuro. Basándome en una estructura de proyectos Decompose de ejemplos pude reconstruir su idea creando estas clases:

navigation.**Component**: Interfaz con método render().

navigation.**Root**: es es @composable principal. Llamado desde Main.kt por Window{ AppTheme {}}. Los demas @composables de la aplicación son hijos y están por debajo a nivel jerárquico.

navigation.**RootComponent**: Representa al componente principal de la aplicación.

Declara acciones de navegación, por ej.
* onSettingsNavigationItem(): al navegar a la pantalla de configuración
* onRadioNavigationItem(): al navegar al listado de radios

Y contiene una clase sellada Child donde clada subclase representa a una pantalla a la que se puede navegar, y que tienen todas un miembro Component, es decir, el objeto que se presentará (render()), por ej. 
* class Welcome(override val component: Component) : Child()
* class Settings(override val component: Component) : Child()

navigation.**RootComponentImpl**: Es la implementación del anterior. 

* Se da forma a las acciones de navegación, para presentarlas en primer plano al ejecutarse el evento.
* Se da forma al método render (este componente representa a RootComponent)
* Contiene el atributo stack que pantalla se muestra al inicio (initialConfiguration), cuales estarán disponibles (source), y entre otras cosas una referencia al método que fabrique instancias de los componentes utilizar (childFactory).
* Similar a su clase base, declara una clase sellada Config con subclases que representa cada una pantalla disponible para seleccionar.

La idea principal de decompose es que al navegar haciendo un click, por ejemplo, este click dispare un evento de acción de navegación (primer item de la lista) y el cuerpo de este método maneje siempre subclases de Config. Al llamar a bringToFront() con esta configuración, decompose determina cual componente utilizar basándose en el atributo stack (segundo item de la lista). El @composable navigation.Root escucha cambios sobre el stack, por lo tanto al haber una modificación se vuelve a llamar a su método Children() el cual llama a Scaffold() que a su vez llama al método render() de este nuevo componente a presentar en pantalla