# Encapsulamiento

El encapsulamiento es el principio que oculta los atributos y el funcionamiento interno de un objeto (privados) y expone solo los métodos públicos necesarios para interactuar con él. 

Su importancia está en que evita modificaciones inválidas, reduce el acoplamiento y mejora el mantenimiento: se puede cambiar la implementación interna de una clase sin afectar a quienes la usan.

**Relación con los principios SOLID:**

- **SRP (Responsabilidad Única):** cada clase se ocupa de proteger su propio estado y de aplicar sus propias reglas.
- **OCP (Abierto/Cerrado):** como los detalles internos están ocultos, las demás clases no dependen de ellos y el sistema se puede extender con menos impacto.
- **ISP (Segregación de Interfaces):** se publican solo las operaciones que las otras clases necesitan.

**Relación con los patrones de diseño:** en el proyecto, **Factory Method** encapsula la creación de las notificaciones dentro de los creadores, y en **Observer** el sujeto mantiene privada su lista de observadores, que solo cambia mediante `agregarObserver()` y `quitarObserver()`.

## Ejemplo en el proyecto

El siguiente fragmento parte del diagrama de clases final e incluye solo las clases seleccionadas: `Etapa`, `Observacion` y `Usuario`. Se agregaron los métodos de consulta y de validación necesarios para mostrar el fundamento.

![Fragmento del diagrama de clases - Encapsulamiento](/diagramas/01-diagrama-clases/diagrama-doo-encapsulamiento-148197.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/diagrama-doo-encapsulamiento-148197.png)

**Cómo refleja el encapsulamiento:** el signo `-` indica que un miembro es privado y el signo `+`, que es público. Todos los atributos de las tres clases son privados, y solo se accede a ellos por medio de métodos públicos.

**Justificación técnica:**

- El atributo `estado` de `Etapa` es privado, por lo que ninguna otra clase puede asignarle un valor directamente. El único camino es `actualizarEstado()`.
- El método `esEstadoValido()` también es privado, porque es una regla interna que las demás clases no necesitan conocer.
- `Usuario` mantiene privadas sus `credenciales` y ofrece `autenticar()`: verifica los datos sin mostrarlos.
- Las relaciones entre las clases se apoyan en métodos públicos y no en la estructura interna de cada una.

## Ejemplo de Código

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Usuario {
    private String nombre;

    public Usuario(String nombre) {
        this.nombre = nombre;
    }
}

class Observacion {
    private String texto;
    private Usuario autor;

    public Observacion(String texto, Usuario autor) {
        this.texto = texto;
        this.autor = autor;
    }

    public String getTexto() {
        return texto;
    }
}

class Etapa {
    private static final List<String> ESTADOS_VALIDOS =
        List.of("Pendiente", "En curso", "Pausado", "Finalizado");

    private String nombre;
    private String estado;
    private Usuario responsableEtapa;
    private List<Observacion> observaciones = new ArrayList<>();

    public Etapa(String nombre, Usuario responsableEtapa) {
        this.nombre = nombre;
        this.responsableEtapa = responsableEtapa;
        this.estado = "Pendiente";
    }

    public String getEstado() {
        return estado;
    }

    public boolean actualizarEstado(String nuevoEstado) {
        if (!esEstadoValido(nuevoEstado)) {
            return false;
        }
        estado = nuevoEstado;
        return true;
    }

    public Observacion agregarObservacion(String texto, Usuario autor) {
        Observacion observacion = new Observacion(texto, autor);
        observaciones.add(observacion);
        return observacion;
    }

    public List<Observacion> getObservaciones() {
        return Collections.unmodifiableList(observaciones);
    }

    private boolean esEstadoValido(String estado) {
        return ESTADOS_VALIDOS.contains(estado);
    }
}
```

**Justificación técnica:**

- Una instrucción como `etapa.estado = "Cualquiera"` no compila fuera de la clase, porque `estado` es `private`.
- Todo cambio pasa por `actualizarEstado()`, que solo acepta los cuatro estados definidos en el caso de uso "Actualizar Estado de la Etapa": pendiente, en curso, pausado y finalizado.
- `getObservaciones()` devuelve una lista de solo lectura. Así, otra clase puede consultar las observaciones, pero para sumar una debe usar `agregarObservacion()`.
- Si más adelante cambia la forma de validar los estados, se modifica solamente `Etapa` y el resto del sistema sigue funcionando igual.