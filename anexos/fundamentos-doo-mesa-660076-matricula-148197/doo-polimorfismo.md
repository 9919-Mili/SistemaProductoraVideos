# Polimorfismo

El polimorfismo es la capacidad de que objetos de distintas clases respondan al mismo mensaje, cada uno con su propio comportamiento, a través de una clase padre o de una interfaz común.

Su importancia está en que quien envía el mensaje trabaja con la abstracción y no necesita saber de qué clase concreta es cada objeto. Así se evitan los condicionales por tipo y el sistema se puede extender con facilidad.

**Relación con los principios SOLID:**

- **OCP (Abierto/Cerrado):** se agregan comportamientos con clases nuevas, sin modificar el código que envía el mensaje.
- **LSP (Sustitución de Liskov):** cualquier implementación debe poder usarse en lugar de otra y respetar el mismo contrato.
- **DIP (Inversión de Dependencias):** quien envía el mensaje depende de la interfaz y no de las clases concretas.

**Relación con los patrones de diseño:** es la base de **Observer**, el patrón de comportamiento aplicado en el proyecto, donde cada observador reacciona a su manera ante el mismo aviso. También se usa en **Strategy**, que permite intercambiar distintas formas de resolver una misma tarea.

## Ejemplo en el proyecto

El siguiente fragmento es el diagrama del patrón Observer del proyecto, con todas sus clases: las interfaces `Subject` y `Observer`, la clase abstracta `ElementoObservable`, los elementos observados `Proyecto`, `Etapa` y `Tarea`, y los observadores `ServicioNotificaciones`, `ResponsableDelProyecto`, `Coordinador` y `DashboardAdministrador`.

![Fragmento del diagrama de clases - Polimorfismo](/diagramas/01-diagrama-clases/01-patron-comportamiento-observer.png)

[Ver diagrama en detalle](/diagramas/01-diagrama-clases/01-patron-comportamiento-observer.png)

**Cómo refleja el polimorfismo:** `ServicioNotificaciones`, `ResponsableDelProyecto`, `Coordinador` y `DashboardAdministrador` implementan la misma interfaz `Observer`. Las cuatro tienen el método `actualizar()`, pero cada una lo resuelve de una forma distinta.

**Justificación técnica:**

- `ElementoObservable` guarda una lista de `Observer` y no atributos con tipos concretos. Para ella, todos los observadores son iguales.
- `Proyecto`, `Etapa` y `Tarea` comparten el comportamiento de `ElementoObservable`, por lo que las tres pueden avisar sus cambios de la misma manera.
- El mensaje es siempre el mismo, `actualizar(subject)`. La respuesta depende de la clase real del objeto que lo recibe.

## Ejemplo de Código

```java
import java.util.ArrayList;
import java.util.List;

interface Subject {
    void agregarObserver(Observer o);
    void quitarObserver(Observer o);
    void notificar();
}

interface Observer {
    void actualizar(Subject subject);
}

abstract class ElementoObservable implements Subject {
    private List<Observer> observadores = new ArrayList<>();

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

class Proyecto extends ElementoObservable { }

class Etapa extends ElementoObservable { }

class Tarea extends ElementoObservable { }

class ServicioNotificaciones implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("Se envía un aviso por el cambio");
    }
}

class ResponsableDelProyecto implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("Se actualizan la vista y los pendientes del responsable");
    }
}

class Coordinador implements Observer {
    @Override
    public void actualizar(Subject subject) {
        System.out.println("El coordinador recibe una alerta de seguimiento");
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

- La línea clave es `o.actualizar(this)`. Es una sola instrucción, pero produce cuatro resultados distintos según el objeto que haya en la lista.
- El método que se ejecuta se decide en tiempo de ejecución, de acuerdo con la clase real del objeto. Esto se conoce como enlace dinámico.
- `ElementoObservable` no usa `if` ni `instanceof` para distinguir a los observadores, porque depende únicamente de la interfaz `Observer` (DIP).
- Para agregar una nueva reacción se crea otra clase que implemente `Observer`, y el método `notificar()` no cambia (OCP).