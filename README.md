# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.



#  Proyecto React – Aplicación Interactiva

Este proyecto fue desarrollado con **React** como parte de un ejercicio práctico para aplicar conceptos clave del desarrollo con componentes, manejo de estado y flujo de datos.  
El repositorio incluye el código fuente, los componentes principales y tres nuevos componentes adicionales creados para mejorar la funcionalidad y el diseño.

---

##  Análisis del Proyecto

### 1. ¿Cómo se aplica el flujo de datos unidireccional en este proyecto?

En esta aplicación, el flujo de datos unidireccional se cumple porque la **información siempre viaja desde los componentes padres hacia los hijos**.  
Los componentes hijos solo reciben datos (por medio de *props*) y notifican al padre mediante funciones cuando ocurre un evento o interacción.  
Esto evita confusiones, mantiene la lógica central en un solo lugar y asegura que la aplicación tenga un **control claro y predecible del estado**.  

>  Esto significa que el control del flujo está bien definido: el padre decide qué mostrar, y los hijos solo reflejan esos datos.

---

### 2. ¿Qué papel cumple el estado (`useState`) en los diferentes componentes y cómo influye en el renderizado?

El hook `useState` actúa como el **motor de cambio** de cada componente.  
Guarda valores que pueden modificarse con la interacción del usuario o con la lógica del programa.  
Cada vez que el estado cambia, React **detecta automáticamente la modificación y vuelve a renderizar solo el componente afectado**, sin necesidad de recargar toda la página.  

> Esto mejora el rendimiento y hace que la interfaz responda de forma inmediata a las acciones del usuario (como escribir, hacer clic o eliminar elementos).

---

### 3. ¿Por qué es importante separar la UI en componentes reutilizables y puros?

Dividir la interfaz en componentes pequeños, reutilizables y puros es esencial para **mantener un código ordenado y escalable**.  
Cada componente tiene una sola responsabilidad, lo que facilita su mantenimiento, pruebas y reuso en distintas partes del proyecto.  
Los componentes **puros**, al no depender de factores externos ni modificar datos directamente, ayudan a **evitar errores y comportamientos inesperados**.

> 🔧 En otras palabras, los componentes funcionan como piezas de Lego: se pueden combinar de distintas formas para construir interfaces más complejas sin romper la estructura.

---

### 4. ¿Qué ventajas aporta el uso de JSX declarativo frente al enfoque imperativo del DOM tradicional?

El JSX declarativo permite **enfocarse en el resultado final**, no en los pasos que el navegador debe seguir para llegar a él.  
Esto hace que el código sea **más intuitivo y legible**, porque describe *qué* debe mostrarse y no *cómo* se debe construir en el DOM.  
Además, React se encarga de actualizar solo las partes necesarias, lo que mejora la eficiencia y evita errores típicos del manejo manual del DOM.

>  Con JSX, el desarrollador piensa en “componentes y estados”, no en “nodos y elementos del DOM”.

---

### 5. ¿Cómo podrías mejorar la app agregando tres componentes nuevos sin romper la coherencia del diseño ni la lógica?

Podría mejorar la aplicación añadiendo tres componentes complementarios que sigan el mismo estilo visual y estructura lógica:

1. **`Navbar`**  
   - Permite una navegación más clara entre secciones o vistas.  
   - Mejora la experiencia del usuario sin modificar el estado principal.

2. **`CardInfo`**  
   - Muestra información o estadísticas en formato visual atractivo.  
   - Puede recibir datos por props y reutilizarse varias veces.

3. **`Modal`**  
   - Presenta información o formularios en ventanas emergentes.  
   - No interfiere con el flujo principal y puede controlarse con un estado local.

>  Estos componentes amplían la funcionalidad sin alterar la lógica base, manteniendo la coherencia del diseño general.

---

##  Componentes adicionales

| Componente | Propósito | Cómo funciona |
|-------------|------------|----------------|
| `Navbar` | Barra de navegación superior | Permite moverse entre secciones, mantiene la consistencia visual. |
| `CardInfo` | Mostrar datos o estadísticas dinámicas | Recibe props del componente padre y renderiza información visualmente. |
| `Modal` | Ventana emergente para formularios o detalles | Controlado mediante un estado booleano (`true` / `false`). |

---

## 🚀 Instrucciones para ejecutar el proyecto

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/nombre-del-repositorio.git

# Entrar a la carpeta del proyecto
cd nombre-del-repositorio

# Instalar dependencias
npm install

# Ejecutar la aplicación
npm start
