## Despliegue

En el directorio raíz del proyecto, para crear las imágenes:  

```bash
docker compose build
```

Para desplegar los contenedores:  

```bash
docker compose up -d
```

Para parar los contenedores:

```bash
docker compose down
```

## Estructura del proyecto

proyecto24-gb01  
├── proyecto24-gb01-contenidos  
│   ├── Dockerfile  
│   └── requirements.txt  
├── proyecto24-gb01-estadisticas  
│   ├── Dockerfile  
│   └── requirements.txt  
├── proyecto24-gb01-interfaz  
│   └── medifliifrontend  
│       ├── config  
        │   └── default.conf  
│       └── Dockerfile  
└── proyecto24-gb01-usuarios  
    ├── Dockerfile  
    └── pom.xml  
  