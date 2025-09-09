# 🗣️ Adivina el Día de la Semana

Un juego interactivo de reconocimiento de voz donde debes adivinar un día de la semana aleatorio usando tu voz.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Web Speech API](https://img.shields.io/badge/Web%20Speech%20API-4285F4?style=for-the-badge&logo=google&logoColor=white)

## 🎯 Descripción

Este es un juego web que utiliza la **Web Speech API** para reconocimiento de voz. El objetivo es simple: adivina el día de la semana que la aplicación ha seleccionado aleatoriamente, pero solo usando tu voz.

### ✨ Características principales

- 🎲 Selección aleatoria de días de la semana
- 🎤 Reconocimiento de voz en español
- 💬 Feedback visual y de audio
- 🔄 Reinicio automático del juego
- 📱 Interfaz responsive y amigable
- 🎨 Alertas visuales atractivas con SweetAlert2

## 🚀 Cómo funciona

1. **Inicio**: La aplicación selecciona un día de la semana al azar
2. **Escucha**: El micrófono se activa automáticamente
3. **Habla**: Di en voz alta el día que crees que es
4. **Respuesta**: La app te muestra lo que detectó
5. **Verificación**: Si aciertas, ¡celebras! Si no, puedes intentar de nuevo
6. **Reinicio**: Después de acertar, el juego se reinicia automáticamente

## 🛠️ Tecnologías utilizadas

- **JavaScript ES6+**: Lógica principal del juego
- **Web Speech API**: Para el reconocimiento de voz
- **SweetAlert2**: Para alertas y notificaciones atractivas
- **HTML5**: Estructura de la aplicación
- **CSS3**: Estilos y diseño responsive

## 📋 Requisitos previos

- Navegador web moderno que soporte Web Speech API
- Micrófono funcional
- Conexión a internet (para SweetAlert2 CDN)

### 🌐 Navegadores compatibles

- ✅ Google Chrome (Recomendado)
- ✅ Microsoft Edge
- ✅ Firefox (con configuración adicional)
- ✅ Safari (limitado)

## 🎮 Cómo jugar

1. **Abre la aplicación** en tu navegador
2. **Permite el acceso** al micrófono cuando se solicite
3. **Escucha** que el reconocimiento de voz esté activo
4. **Di claramente** uno de estos días:
   - Lunes
   - Martes
   - Miércoles
   - Jueves
   - Viernes
   - Sábado
   - Domingo
5. **Espera** la respuesta del juego
6. **¡Diviértete** intentando adivinar!

## 📁 Estructura del proyecto

```
📦 adivina-el-dia/
├── 📄 index.html          # Archivo principal HTML
├── 📄 script.js           # Lógica del juego
├── 📄 styles.css          # Estilos CSS (opcional)
└── 📄 README.md           # Este archivo
```

## 🔧 Instalación y uso

1. **Clona** este repositorio:
   ```bash
   git clone https://github.com/Juanmd14/adivina-el-dia
   ```

2. **Navega** al directorio del proyecto:
   ```bash
   cd adivina-el-dia
   ```

3. **Abre** `index.html` en tu navegador web

4. **¡Empieza a jugar!** 🎉

## 🎨 Personalización

Puedes personalizar fácilmente:

- **Idioma**: Cambia `reconocimiento.lang = "es-ES"` por otro código de idioma
- **Palabras**: Modifica el array `diasSemana` para usar otras palabras
- **Estilos**: Personaliza los colores y estilos de SweetAlert2
- **Tiempo**: Ajusta el `timer: 1500` para cambiar la duración de las notificaciones

## 🐛 Solución de problemas

### El micrófono no funciona
- Verifica que hayas dado permisos al navegador
- Asegúrate de usar HTTPS en producción
- Revisa que tu micrófono esté funcionando

### El reconocimiento no es preciso
- Habla claramente y sin prisa
- Asegúrate de estar en un ambiente silencioso
- Verifica que el idioma esté configurado correctamente

### La aplicación no carga
- Verifica tu conexión a internet
- Revisa la consola del navegador para errores
- Asegúrate de que todos los archivos estén en el directorio correcto

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si quieres mejorar este proyecto:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**[Juan Garcia]** - *Desarrollador Principal*

- GitHub: [@Juanmd14](https://github.com/Juanmd14)
- LinkedIn: [Juan Manuel García](https://www.linkedin.com/in/juangarcia14/)

## 🙏 Agradecimientos

- [SweetAlert2](https://sweetalert2.github.io/) por las hermosas alertas
- [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) por hacer posible el reconocimiento de voz
- La comunidad de desarrolladores por la inspiración

---

⭐ ¡No olvides dar una estrella al proyecto si te gustó!

🎤 **¿Listo para poner a prueba tu voz?** ¡Empieza a jugar ahora!