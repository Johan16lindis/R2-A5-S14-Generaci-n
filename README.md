# Generación de imágenes mediante DCGAN y Stable Diffusion

## Descripción del proyecto

En este proyecto se exploran diferentes métodos de generación de imágenes utilizando modelos de aprendizaje profundo. Se desarrollan dos enfoques principales: las Redes Generativas Adversarias Convolucionales (DCGAN) y los modelos de difusión mediante Stable Diffusion.

El trabajo busca poner en práctica los conceptos de los modelos generativos, desde el procesamiento de los datos y la configuración de las arquitecturas hasta el entrenamiento, la creación de imágenes artificiales y la evaluación de los resultados obtenidos.

## Objetivos del proyecto

- Desarrollar un modelo DCGAN con PyTorch para producir imágenes artificiales.
- Estudiar la interacción entre el generador y el discriminador durante el aprendizaje.
- Realizar ajustes a Stable Diffusion utilizando LoRA para adaptar el modelo.
- Comparar los enfoques de generación y reconocer sus principales ventajas y dificultades.
- Identificar los recursos computacionales necesarios para ejecutar cada implementación.

## Herramientas y tecnologías

Para el desarrollo de las prácticas se utilizaron las siguientes herramientas:

- Python
- Google Colab
- PyTorch
- Torchvision
- Hugging Face
- Diffusers
- Transformers
- PEFT
- LoRA
- NumPy
- Matplotlib

## Desarrollo de las implementaciones

### 1. Generación de imágenes con DCGAN

Se construyó una arquitectura DCGAN orientada a la creación de rostros humanos artificiales, empleando el conjunto de imágenes LFW como fuente de entrenamiento.

Dentro de este desarrollo se realizaron las siguientes actividades:

- Importación y acondicionamiento del conjunto de datos.
- Normalización y transformación de las imágenes.
- Diseño de las redes generadora y discriminadora.
- Configuración del proceso de entrenamiento.
- Seguimiento del comportamiento de las funciones de pérdida.
- Creación y visualización de nuevas imágenes generadas por el modelo.

### 2. Adaptación de Stable Diffusion utilizando LoRA

En esta segunda parte se trabajó con Stable Diffusion, un modelo de generación de imágenes basado en difusión. Se aplicó la técnica LoRA para realizar una adaptación del modelo original con una menor cantidad de parámetros entrenables.

El procedimiento contempló:

- Configuración y carga del modelo base.
- Organización de las imágenes para el entrenamiento.
- Integración de los componentes de LoRA.
- Ajuste de los parámetros del modelo mediante fine-tuning.
- Monitoreo de las pérdidas durante el entrenamiento.
- Generación de imágenes a partir de descripciones de texto (*prompts*).

## Pasos para ejecutar los notebooks

1. Clonar o descargar este repositorio desde GitHub.
2. Ingresar a Google Colab y cargar los archivos `.ipynb`.
3. Seleccionar un entorno de ejecución con aceleración por GPU.
4. Instalar las librerías y paquetes requeridos por cada notebook.
5. Ejecutar las instrucciones en el orden establecido, desde la primera celda hasta finalizar el proceso.
6. Revisar las imágenes generadas y los resultados del entrenamiento.

## Resultados y observaciones

Durante el desarrollo se exploraron dos estrategias diferentes para crear imágenes mediante inteligencia artificial. La DCGAN permitió estudiar el aprendizaje adversarial y observar cómo el generador mejora progresivamente sus resultados mediante la retroalimentación del discriminador.

Por otra parte, Stable Diffusion permitió experimentar con la generación de contenido visual a partir de instrucciones textuales y la adaptación de modelos previamente entrenados mediante LoRA.

El desempeño de ambas implementaciones depende de factores como la disponibilidad de GPU, la cantidad y calidad de los datos, los parámetros de entrenamiento y el tiempo de procesamiento. También es importante comprobar que los adaptadores LoRA se carguen correctamente al momento de generar las imágenes.

## Conclusiones

El desarrollo de estas prácticas permitió ampliar los conocimientos sobre las arquitecturas generativas y su aplicación en el procesamiento de imágenes. Tanto las redes DCGAN como los modelos de difusión ofrecen alternativas interesantes para producir contenido visual sintético, aunque utilizan mecanismos de funcionamiento diferentes.

Finalmente, la experiencia permitió reconocer la importancia de la preparación de los datos, la configuración de los modelos y los recursos de hardware para obtener resultados satisfactorios en proyectos de Deep Learning.
