# Encapsulamiento

El encapsulamiento es el principio que oculta los atributos y el funcionamiento interno de un objeto (privados) y expone solo los métodos públicos necesarios para interactuar con él. 

Su importancia está en que evita modificaciones inválidas, reduce el acoplamiento y mejora el mantenimiento: se puede cambiar la implementación interna de una clase sin afectar a quienes la usan.

**Relación con los principios SOLID:**

- **SRP (Responsabilidad Única):** cada clase se ocupa de proteger su propio estado y de aplicar sus propias reglas.
- **OCP (Abierto/Cerrado):** como los detalles internos están ocultos, las demás clases no dependen de ellos y el sistema se puede extender con menos impacto.
- **ISP (Segregación de Interfaces):** se publican solo las operaciones que las otras clases necesitan.

**Relación con los patrones de diseño:** en el proyecto, **Factory Method** encapsula la creación de las notificaciones dentro de los creadores, y en **Observer** el sujeto mantiene privada su lista de observadores, que solo cambia mediante `agregarObserver()` y `quitarObserver()`.

## Ejemplo en el proyecto

El siguiente fragmento es un recorte del diagrama de clases final del proyecto y muestra la clase `Observacion`, con sus atributos y métodos.

![Fragmento del diagrama de clases - Encapsulamiento](/diagramas/01-diagrama-clases/diagrama-doo-encapsulamiento-148197.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/diagrama-doo-encapsulamiento-148197.png)

**Cómo refleja el encapsulamiento:** los atributos `texto`, `fecha` y `autor` son privados (cuadrado rojo) y los métodos son públicos (círculo verde). Las demás clases solo pueden usar los métodos públicos.

**Justificación técnica:**

- El atributo `texto` es privado. Para modificarlo hay que usar `actualizarObservacion()` o `editarObservacion()`.
- `Observacion` se relaciona con `Usuario` mediante el atributo privado `autor`, que se asigna en `crearObservacion()`.
- Las demás clases dependen de los métodos públicos y no de cómo `Observacion` guarda sus datos.

## Ejemplo de Código

```java
import java.util.Date;

class Observacion {
    private String texto;
    private Date fecha;
    private Usuario autor;

    public Observacion crearObservacion(String nombreEtapaContenedora, String nombreObservacion,
                                        Usuario nombreUsuario, String texto) {
        this.texto = texto;
        this.fecha = new Date();
        this.autor = nombreUsuario;
        return this;
    }

    public boolean actualizarObservacion(String nombreEtapaContenedora, String nombreObservacion,
                                         String texto) {
        if (texto == null || texto.isEmpty()) {
            return false;
        }
        this.texto = texto;
        return true;
    }

    public Observacion editarObservacion(String texto) {
        this.texto = texto;
        return this;
    }
}
```

**Justificación técnica:**

- Una instrucción como `observacion.texto = "Otro texto"` no compila fuera de la clase, porque `texto` es `private`.
- `actualizarObservacion()` controla el cambio: si el texto está vacío, devuelve `false` y el dato no se modifica.
- La clase administra sus propios datos, y el resto del sistema solo los cambia mediante sus métodos públicos.