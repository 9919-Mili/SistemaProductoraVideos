# Abstracción


La abstracción es el principio que permite modelar solo las características esenciales de un objeto y ocultar los detalles que no son necesarios para usarlo. Se enfoca en **qué** hace un objeto y no en **cómo** lo hace.

Su importancia está en que reduce la complejidad del sistema y facilita el mantenimiento. Cuando una clase depende de una abstracción (una interfaz o una clase abstracta) y no de una clase concreta, el diseño es más flexible y se puede extender sin romper lo que ya funciona.

**Relación con los principios SOLID:**

- **DIP (Inversión de Dependencias):** es la relación más directa. Las clases de alto nivel dependen de abstracciones y no de clases concretas.
- **ISP (Segregación de Interfaces):** cada abstracción debe ser pequeña y específica, para que ninguna clase implemente métodos que no usa.
- **OCP (Abierto/Cerrado):** se pueden agregar nuevas implementaciones de una abstracción sin modificar las clases que la usan.

**Relación con los patrones de diseño:** en el proyecto, **Factory Method** usa la interfaz `Notificacion` para que el creador no conozca el tipo concreto que se envía, y **Composite** usa la interfaz `IGestorComponentes` para tratar igual a un elemento suelto y a un grupo de elementos.

## Ejemplo en el proyecto

El siguiente diagrama corresponde al patrón Factory Method del proyecto. La abstracción se ve en la interfaz `Notificacion` y en la clase abstracta `NotificacionCreador`.

![Fragmento del diagrama de clases - Abstracción](/diagramas/01-diagrama-clases/01-patron-creacional-factory-method.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/01-patron-creacional-factory-method.png)

**Cómo refleja la abstracción:** `Notificacion` representa lo esencial de cualquier notificación: se puede preparar y se puede enviar. Las líneas punteadas con triángulo vacío indican que `EmailNotificacion`, `SmsNotificacion` y `NotificacionInterna` implementan esa interfaz. La flecha "usa" muestra que `NotificacionCreador` depende de la interfaz y no de una notificación concreta.

**Justificación técnica:**

- `Notificacion` declara las operaciones `prepararNotificacion()` y `enviarNotificacion()`, pero no define cómo se resuelven.
- Cada clase concreta guarda su propio detalle: `direccionCorreo`, `numeroTelefono` o `usuarioDestinatario`. `NotificacionCreador` no necesita conocerlos.
- Los creadores concretos `EmailNotificacionCreador`, `SmsNotificacionCreador` y `NotificacionInternaCreador` son los únicos que saben qué notificación se crea.

## Ejemplo de Código

```java
interface Notificacion {
    void enviarNotificacion();
    boolean prepararNotificacion();
}

class EmailNotificacion implements Notificacion {
    private String direccionCorreo;

    @Override
    public void enviarNotificacion() {
        System.out.println("Email enviado a " + direccionCorreo);
    }

    @Override
    public boolean prepararNotificacion() {
        return direccionCorreo != null;
    }
}

class SmsNotificacion implements Notificacion {
    private String numeroTelefono;

    @Override
    public void enviarNotificacion() {
        System.out.println("SMS enviado al " + numeroTelefono);
    }

    @Override
    public boolean prepararNotificacion() {
        return numeroTelefono != null;
    }
}

class NotificacionInterna implements Notificacion {
    private Usuario usuarioDestinatario;

    @Override
    public void enviarNotificacion() {
        System.out.println("Notificación interna enviada");
    }

    @Override
    public boolean prepararNotificacion() {
        return usuarioDestinatario != null;
    }
}

abstract class NotificacionCreador {
    public void enviar() {
        Notificacion notificacion = crearNotificacion();
        if (notificacion.prepararNotificacion()) {
            notificacion.enviarNotificacion();
        }
    }

    protected abstract Notificacion crearNotificacion();
}

class EmailNotificacionCreador extends NotificacionCreador {
    @Override
    public Notificacion crearNotificacion() {
        return new EmailNotificacion();
    }
}

class SmsNotificacionCreador extends NotificacionCreador {
    @Override
    public Notificacion crearNotificacion() {
        return new SmsNotificacion();
    }
}

class NotificacionInternaCreador extends NotificacionCreador {
    @Override
    public Notificacion crearNotificacion() {
        return new NotificacionInterna();
    }
}
```

**Justificación técnica:**

- En `enviar()`, la variable es de tipo `Notificacion`. El método trabaja con la interfaz, sin saber si se trata de un email, un SMS o una notificación interna.
- En `NotificacionCreador` no aparecen los nombres de las notificaciones concretas. Esto demuestra que depende de una abstracción (DIP).
- Si se incorpora otro tipo de notificación, se agregan clases nuevas y el método `enviar()` no se modifica (OCP).