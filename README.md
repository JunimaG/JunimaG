# ¡Hola! Soy Juan Gatica
Bienvenido a mi repositorio personal. Este espacio funciona como mi carta de presentación en GitHub, donde comparto quién soy, qué hago y en qué estoy trabajando.

## Sobre mí
- Estudiante de **Ingeniería Eléctrica** y **Licenciatura en Ciencias Físicas**.
- Apasionado por la programación y el desarrollo de soluciones prácticas.  
- Me interesa la intersección entre la física, la electrónica y el software.  
- Siempre aprendiendo y explorando nuevas tecnologías.

## Tecnologías y lenguajes que manejo
- **Python**  
- **C**  
- **C++**  
- **Arduino**  
- **Markdown**  

## Áreas de interés
- Programación y automatización.
- Electrónica y microcontroladores.  
- Física computacional.
- Simulaciones y análisis de datos.  
- Desarrollo de proyectos interdisciplinarios.
- Astrofísica.

## Gracias por visitar mi perfil
Si te interesa lo que hago, ¡no dudes en seguirme o ver mis repositorios!

from statistics import fmean


def summarize_readings(values: list[float]) -> dict[str, float]:
    if not values:
        raise ValueError("La lista de lecturas no puede estar vacía.")
    if any(not isinstance(v, (int, float)) or isinstance(v, bool) for v in values):
        raise TypeError("Todos los valores deben ser numéricos.")

    clean = [float(v) for v in values]
    return {
        "min": min(clean),
        "max": max(clean),
        "mean": fmean(clean),
    }


if __name__ == "__main__":
    data = [22.4, 23.1, 21.8, 22.9]
    print(summarize_readings(data))
