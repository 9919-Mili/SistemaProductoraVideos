# Abstracción


La abstracción es el principio que permite modelar solo las características esenciales de un objeto y ocultar los detalles que no son necesarios para usarlo. Se enfoca en **qué** hace un objeto y no en **cómo** lo hace.

Su importancia está en que reduce la complejidad del sistema y facilita el mantenimiento. Cuando una clase depende de una abstracción (una interfaz o una clase abstracta) y no de una clase concreta, el diseño es más flexible y se puede extender sin romper lo que ya funciona.

**Relación con los principios SOLID:**

- **DIP (Inversión de Dependencias):** es la relación más directa. Las clases de alto nivel dependen de abstracciones y no de clases concretas.
- **ISP (Segregación de Interfaces):** cada abstracción debe ser pequeña y específica, para que ninguna clase implemente métodos que no usa.
- **OCP (Abierto/Cerrado):** se pueden agregar nuevas implementaciones de una abstracción sin modificar las clases que la usan.

**Relación con los patrones de diseño:** en el proyecto, **Factory Method** usa la interfaz `Notificacion` para que el creador no conozca el tipo concreto que se envía, y **Composite** usa la interfaz `IGestorComponentes` para tratar igual a un elemento suelto y a un grupo de elementos.

## Ejemplo en el proyecto


El siguiente fragmento parte del diagrama de DIP del proyecto e incluye solo las clases vinculadas con la abstracción: `Etapa`, `Usuario`, `Observacion`, `Adjunto` y las interfaces `IExtractorNombre` e `IAgregarObjeto`.

![Fragmento del diagrama de clases - Abstracción](/diagramas/01-diagrama-clases/diagrama-doo-abstraccion-148197.png)


[Ver diagrama en detalle](/diagramas/01-diagrama-clases/diagrama-doo-abstraccion-148197.png)

**Cómo refleja la abstracción:** las flechas que salen de `Etapa` llegan a interfaces y no a clases concretas. `IExtractorNombre` representa "algo que tiene un nombre" e `IAgregarObjeto` representa "algo que se puede agregar a una etapa". Las líneas punteadas con triángulo indican que `Usuario`, `Observacion` y `Adjunto` son quienes implementan esos contratos.


**Justificación técnica:**

- `Etapa` conoce únicamente las operaciones `obtenerNombre()` y `agregarObjeto()`. No conoce la URL de un adjunto ni el texto de una observación.
- Cada interfaz contiene solo lo esencial, porque declara un único método y no define cómo se resuelve.
- Se reduce el acoplamiento: un cambio interno en `Adjunto` u `Observacion` no obliga a modificar `Etapa`


## Ejemplo de Código


```java
import java.util.ArrayList;
import java.util.List;

interface IExtractorNombre {
    String obtenerNombre();
}

interface IAgregarObjeto {
    void agregarObjeto();
}

class Usuario implements IExtractorNombre {
    private String nombre;

    public Usuario(String nombre) {
        this.nombre = nombre;
    }

    @Override
    public String obtenerNombre() {
        return nombre;
    }
}

class Observacion implements IAgregarObjeto {
    private String texto;
    private IExtractorNombre autor;

    public Observacion(String texto, IExtractorNombre autor) {
        this.texto = texto;
        this.autor = autor;
    }

    @Override
    public void agregarObjeto() {
        System.out.println("Observación de " + autor.obtenerNombre() + ": " + texto);
    }
}

class Adjunto implements IAgregarObjeto {
    private String url;
    private String descripcion;

    public Adjunto(String url, String descripcion) {
        this.url = url;
        this.descripcion = descripcion;
    }

    @Override
    public void agregarObjeto() {
        System.out.println("Adjunto agregado: " + descripcion + " (" + url + ")");
    }
}

class Etapa {
    private String nombre;
    private IExtractorNombre responsableEtapa;
    private List<IAgregarObjeto> elementos = new ArrayList<>();

    public Etapa(String nombre, IExtractorNombre responsableEtapa) {
        this.nombre = nombre;
        this.responsableEtapa = responsableEtapa;
    }

    public void agregarElemento(IAgregarObjeto elemento) {
        elemento.agregarObjeto();
        elementos.add(elemento);
    }

    public String consultarResponsable() {
        return responsableEtapa.obtenerNombre();
    }
}
```

**Justificación técnica:**

- El método `agregarElemento()` recibe un `IAgregarObjeto`. Por eso funciona con una `Observacion`, con un `Adjunto` o con cualquier clase futura que cumpla ese contrato.
- En el código de `Etapa` no aparecen los nombres `Usuario`, `Observacion` ni `Adjunto`. Esto demuestra que depende de abstracciones y no de clases concretas (DIP).
- Si se incorpora un nuevo tipo de elemento, se crea otra clase que implemente `IAgregarObjeto` y `Etapa` no se modifica (OCP).