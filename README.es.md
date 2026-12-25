# Transformación de Möbius del semidisco superior

[English](README.md) · **Español**

¿Por qué una curva de longitud finita parece extenderse sin límite? La transformación $w=(1-z)/(1+z)$ tiene un polo en $z=-1$, justo donde se unen el arco y el diámetro.

[Ver el desarrollo y las figuras](mobius_transformation.ipynb)

## Del semidisco al cuarto cuadrante

El arco se transforma en el semieje imaginario negativo y el diámetro en el semieje real positivo. El punto interior $z=i/2$ pasa a $w=0.6-0.8i$.

La sección 4 muestra cómo comprobarlo con NumPy. De 1 000 muestras por curva, 874 del arco y 833 del diámetro cumplen $|w|\leq5$. Este límite permite ver la zona cercana al origen. Las dos semirrectas continúan fuera de la figura.

## Ejecución

Las primeras pruebas incluyen el polo y pueden generar avisos de división entre cero. El apéndice contiene dos ejercicios independientes sobre el logaritmo complejo y las condiciones de frontera.

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook mobius_transformation.ipynb
```
