Este articulo explica como instalar y configurar el `pre-commit` para uso local y su integración con `git` para un mejor manejo y revisión de estándares de código antes de su integración al repositorio.

## :memo: Requisitos
- [x] Tener `git` instalado y configurado en tu computadora.
- [x] Haber clonado y tener actualizado el código del repositorio en tu computadora.
- [x] Tener Python 3.7 o una versión mayor.
- [x] Estar parado en la rama `main` con la ultima versión de código.

## :scroll: Instrucciones
1. Instala la librería `pre-commit` en tu computadora:
~~~shell
pip install pre-commit
~~~

2. Activa `pre-commit` en tu entorno de desarrollo:
~~~shell
pre-commit install
~~~

> Ahora cada vez que corras el comando `git commit ...` se verificara la integridad de tu código con las herramientas `black` y `flake8`, para hacer una revisión manual antes de realizar el comit puedes correr el comando `pre-commit run --all-files` y listara los problemas, si se encontró alguno.

## :pushpin: Referencias
- [Pre-commit](https://pre-commit.com/#intro)
- [Flake8](https://flake8.pycqa.org/en/latest/)
- [Black](https://black.readthedocs.io/en/stable/guides/introducing_black_to_your_project.html)