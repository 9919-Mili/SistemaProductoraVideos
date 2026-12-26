# Polimorfismo

El polimorfismo es la capacidad de que objetos de distintas clases respondan al mismo mensaje, cada uno con su propio comportamiento, a través de una clase padre o de una interfaz común.

Su importancia está en que quien envía el mensaje trabaja con la abstracción y no necesita saber de qué clase concreta es cada objeto. Así se evitan los condicionales por tipo y el sistema se puede extender con facilidad.

**Relación con los principios SOLID:**

- **OCP (Abierto/Cerrado):** se agregan comportamientos con clases nuevas, sin modificar el código que envía el mensaje.
- **LSP (Sustitución de Liskov):** cualquier implementación debe poder usarse en lugar de otra y respetar el mismo contrato.
- **DIP (Inversión de Dependencias):** quien envía el mensaje depende de la interfaz y no de las clases concretas.

**Relación con los patrones de diseño:** es la base de **Observer**, el patrón de comportamiento aplicado en el proyecto, donde cada observador reacciona a su manera ante el mismo aviso. También se usa en **Strategy**, que permite intercambiar distintas formas de resolver una misma tarea.

## Ejemplo en el proyecto

El siguiente fragmento parte del diagrama del patrón Observer del proyecto e incluye solo las clases seleccionadas: `Etapa`, las interfaces `Subject` y `Observer`, y tres observadores concretos. Para simplificarlo, `Etapa` implementa `Subject` directamente, sin la clase intermedia `ElementoObservable`.

![Fragmento del diagrama de clases - Polimorfismo](/diagramas/01-diagrama-clases/diagrama-doo-polimorfismo-148197.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/diagrama-doo-polimorfismo-148197.png)

**Cómo refleja el polimorfismo:** `ServicioNotificaciones`, `ResponsableDelProyecto` y `DashboardAdministrador` implementan la misma interfaz `Observer`. Las tres tienen el método `actualizar()`, pero cada una lo resuelve de una forma distinta.

**Justificación técnica:**

- `Etapa` guarda una lista de `Observer` y no tres atributos con tipos concretos. Para ella, todos los observadores son iguales.
- El mensaje es siempre el mismo, `actualizar(subject)`. La respuesta depende de la clase real del objeto que lo recibe.
- Se puede sumar otro observador, como `Coordinador`, sin cambiar la clase `Etapa`.

## Ejemplo de Código

```java
import java.util.ArrayList;
import java.util.List;

interface Observer {
    void actualizar(Subject subject);
}

interface Subject {
    void agregarObserver(Observer o);
    void quitarObserver(Observer o);
    void notificar();
}

class Etapa implements Subject {
    private String estado = "Pendiente";
    private List<Observer> observadores = new ArrayList<>();

    public void actualizarEstado(String nuevoEstado) {
        this.estado = nuevoEstado;
        notificar();
    }

    @Override
    public void agregarObserver(Observer o) {
        observadores.add(o);
    }

    @Override
    public void quitarObserver(Observer o) {
        observadores.remove(o);
    }

    @Override
    public void notificar() {
        for (Observer o : observadores) {
            o.actualizar(this);
        }
    }
}

class ServicioNotificaciones implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("Se envía un mail o WhatsApp con el cambio");
    }
}

class ResponsableDelProyecto implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("Se actualiza la lista de pendientes del responsable");
    }
}

class DashboardAdministrador implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("Se actualizan las métricas del tablero");
    }
}
```

**Justificación técnica:**

- La línea clave es `o.actualizar(this)`. Es una sola instrucción, pero produce tres resultados distintos según el objeto que haya en la lista.
- El método que se ejecuta se decide en tiempo de ejecución, de acuerdo con la clase real del objeto. Esto se conoce como enlace dinámico.
- `Etapa` no usa `if` ni `instanceof` para distinguir a los observadores, porque depende únicamente de la interfaz `Observer` (DIP).
- Para agregar una nueva reacción se crea otra clase que implemente `Observer`, y el método `notificar()` no cambia (OCP).