# plantuml_web
[![Trust Score](https://archestra.ai/mcp-catalog/api/badge/quality/2niuhe/plantuml_web)](https://archestra.ai/mcp-catalog/2niuhe__plantuml_web)
Utilizando nicegui como frontend de PlantUML, puedes desplegar PlantUML en una intranet.

Es un proyecto de demostración de nicegui con un servidor MCP (Model Context Protocol) añadido que expone la funcionalidad de PlantUML a los asistentes de IA.

Versión del jar de Plantuml: plantuml-1.2025.3.jar

![demo](https://github.com/2niuhe/plantuml_web/blob/main/demo_img/demo.png)

## Características

### Interfaz Web
- Editor interactivo de PlantUML con vista previa en vivo
- Guardar y cargar diagramas
- Interfaz de usuario responsiva con paneles redimensionables

### Servidor MCP
- Generar diagramas de PlantUML en formato SVG o PNG
- Validar código de PlantUML con mensajes de error detallados

## Uso:

### Con Docker

```shell
docker build -t plantuml_web_mcp .

# o descargar desde dockerhub
# docker pull  2niuhe/plantuml_web_mcp:latest

docker run -d -p 8080:8080 -p 8765:8765 plantuml_web_mcp:latest
```

Luego puedes acceder a:
- Interfaz web: http://127.0.0.1:8080
- Servidor MCP: http://127.0.0.1:8765/sse

### Sin Docker

```shell
pip install -r requirements.txt
sh start.sh
```

El script de inicio ejecutará:
1. Servidor PlantUML en el puerto 8000
2. Interfaz web en el puerto 8080
3. Servidor MCP en el puerto 8765

## Conectando al Servidor MCP

Puedes conectarte al servidor MCP utilizando cualquier cliente MCP, como Claude Desktop:

1. Abre Claude Desktop
2. Ve a Settings > MCP Servers
3. Añade un nuevo servidor con la URL: `http://localhost:8765/sse`
4. Reinicia Claude Desktop

## Probando el Servidor MCP

Se proporciona un cliente de prueba para verificar la funcionalidad del servidor MCP:

```shell
python test_plantuml_mcp.py http://localhost:8765/sse
```


## Herramientas MCP Disponibles

- `generate_plantuml_image`: Genera una imagen de diagrama a partir de código PlantUML
- `validate_plantuml_syntax`: Valida el código de PlantUML y devuelve el resultado de la validación


### ref

[Home · zauberzeug/nicegui Wiki](https://github.com/zauberzeug/nicegui/wiki)

[How to use nicegui for beginners？ · zauberzeug/nicegui · Discussion #1486](https://github.com/zauberzeug/nicegui/discussions/1486)

[Nicegui example and suggestions · zauberzeug/nicegui · Discussion #1778](https://github.com/zauberzeug/nicegui/discussions/1778)

[NiceGUI](https://nicegui.io/documentation)

[syejing/nicegui-reference-cn: NiceGUI 中文版本文档](https://github.com/syejing/nicegui-reference-cn?tab=readme-ov-file)

[(1) Use NiceGUI to watch images and do it from the COMMAND LINE! - YouTube](https://www.youtube.com/watch?v=eq0k642zQQ8)
