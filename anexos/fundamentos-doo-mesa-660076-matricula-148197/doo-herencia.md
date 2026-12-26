# Herencia

La herencia es el principio por el cual una clase hija recibe los atributos y métodos de una clase padre, y puede agregar o redefinir comportamiento. Expresa una relación **"es un"** entre clases.

Su importancia está en que evita duplicar código. Conviene usarla cuando la relación "es un" es real, porque genera un acoplamiento fuerte entre la clase padre y sus hijas.

**Relación con los principios SOLID:**

- **LSP (Sustitución de Liskov):** un objeto de una clase hija debe poder reemplazar a uno de la clase padre sin que el programa falle.
- **OCP (Abierto/Cerrado):** se agregan nuevas subclases sin modificar la clase padre.

**Relación con los patrones de diseño:** en el proyecto se aplica en **Factory Method**. La clase abstracta `NotificacionCreador` declara el método `crearNotificacion()` y cada clase hija decide qué notificación concreta crear.

## Ejemplo en el proyecto

El siguiente diagrama corresponde al patrón Factory Method del proyecto. La herencia se ve entre la clase padre `NotificacionCreador` y sus hijas `EmailNotificacionCreador`, `SmsNotificacionCreador` y `NotificacionInternaCreador`.

![Fragmento del diagrama de clases - Herencia](/diagramas/01-diagrama-clases/01-patron-creacional-factory-method.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/01-patron-creacional-factory-method.png)

**Cómo refleja la herencia:** la línea continua con triángulo vacío representa la generalización y apunta a la clase padre. `NotificacionCreador` figura en cursiva porque es una clase abstracta: no se pueden crear objetos de ella, solo de sus hijas. Las líneas punteadas hacia `Notificacion` no son herencia, sino realización de una interfaz.

**Justificación técnica:**

- Se cumple la relación "es un": un `EmailNotificacionCreador` es un `NotificacionCreador`, y lo mismo ocurre con los otros dos creadores.
- El método `enviar()` se define una sola vez en la clase padre y las tres hijas lo heredan.
- Cada hija redefine solamente `crearNotificacion()`, que es lo único que cambia según el tipo de notificación.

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

- La palabra `extends` establece la herencia entre cada creador y la clase abstracta `NotificacionCreador`.
- `EmailNotificacionCreador`, `SmsNotificacionCreador` y `NotificacionInternaCreador` no escriben el método `enviar()`: lo heredan. Solo redefinen `crearNotificacion()` con `@Override`.
- Donde se espera un `NotificacionCreador` se puede usar cualquiera de sus hijas y `enviar()` funciona igual (LSP).
- Para agregar otro tipo de notificación se crea una nueva subclase, sin modificar `NotificacionCreador` ni las hijas existentes (OCP).

