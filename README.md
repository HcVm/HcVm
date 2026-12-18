<a href="https://hvega-portfolio.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/dark.svg">
    <img src="./assets/light.svg" width="100%" alt="Héctor Vega · Desarrollador Full Stack · Lima, Perú">
  </picture>
</a>

<div align="center">

**[Portafolio](https://hvega-portfolio.vercel.app/)** · [CV en PDF](https://hvega-portfolio.vercel.app/CV_Hector_Vega.pdf) · [LinkedIn](https://www.linkedin.com/in/hvega96/) · [Correo](mailto:hecvega96@outlook.com)

</div>

Desarrollo aplicaciones web y herramientas para equipos de software. También he trabajado en gestión documental, contratación pública y logística. En **ATLAS** apliqué esa experiencia para que un equipo pueda localizar un expediente sin llamar a cada oficina.

## Cuatro proyectos para explorar

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hcvm-atlas-demo.vercel.app/login"><img src="./assets/atlas.jpg" width="100%" alt="ATLAS · Bandeja de documentos con estado, área y responsable"></a>
<h3>ATLAS</h3>
<p>Vincula un expediente físico con su historial digital mediante un código QR. Entra como invitado y busca <code>AND-002</code> para seguir su recorrido.</p>
<p><code>Next.js</code> <code>Supabase</code></p>
<a href="https://hcvm-atlas-demo.vercel.app/login"><strong>Probar demo ↗</strong></a> · <a href="https://github.com/HcVm/ATLAS">Código</a>
</td>
<td width="50%" valign="top">
<a href="https://hcvm-mcontrol-demo.vercel.app/"><img src="./assets/mcontrol.jpg" width="100%" alt="MCONTROL · Estado de servicios y procesos de una tienda de ejemplo"></a>
<h3>MCONTROL</h3>
<p>Reúne Git, Docker y bases de datos en un panel local. En la demo, busca el pedido <code>1042</code> en los registros para seguirlo de la API al proceso de pedidos.</p>
<p><code>React</code> <code>Express</code> <code>Docker</code></p>
<a href="https://hcvm-mcontrol-demo.vercel.app/"><strong>Probar demo ↗</strong></a> · <a href="https://github.com/HcVm/MCONTROL">Código</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hcvm-lumina-demo.vercel.app/demo"><img src="./assets/lumina.jpg" width="100%" alt="Lumina Aprende · Actividades de lectura, escritura y pronunciación"></a>
<h3>Lumina Aprende</h3>
<p>Combina voz, ilustraciones y trazos para practicar la lectura. Abre el perfil de Luna y elige <strong>Leer cuentos</strong> para explorar la ruta de sílabas.</p>
<p><code>Next.js</code> <code>TypeScript</code></p>
<a href="https://hcvm-lumina-demo.vercel.app/demo"><strong>Probar demo ↗</strong></a>
</td>
<td width="50%" valign="top">
<a href="https://cvs-two.vercel.app/editor"><img src="./assets/foli.jpg" width="100%" alt="Foli · Editor de currículums con vista previa simultánea"></a>
<h3>Foli</h3>
<p>Permite editar un currículum y ver cada cambio en la página. Prueba el mismo perfil en dos plantillas antes de exportarlo a PDF.</p>
<p><code>Next.js</code> <code>Tailwind CSS</code></p>
<a href="https://cvs-two.vercel.app/editor"><strong>Abrir editor ↗</strong></a>
</td>
</tr>
</table>

<details>
<summary><strong>Por dentro · Dos decisiones de implementación</strong></summary>

### Un QR que sigue sirviendo cuando el expediente cambia de área

En ATLAS, el [generador del QR](https://github.com/HcVm/ATLAS/blob/main/lib/qr-generator.ts) utiliza el identificador del documento para crear el enlace. Al registrar un traslado, el equipo actualiza el historial y conserva la etiqueta impresa.

### Cómo distinguir una instalación terminada de una que sigue en curso

En MCONTROL, el proceso podía terminar antes de que la interfaz leyera su última línea. En la [versión renovada del gestor de procesos](https://github.com/HcVm/MCONTROL/blob/codex/mcontrol-ui/server/src/process/processManager.ts) conservo el resultado y las últimas 100 líneas de la operación de paquetes. Estas [pruebas](https://github.com/HcVm/MCONTROL/blob/codex/mcontrol-ui/server/src/process/processManager.test.ts) cubren tanto el éxito como el fallo.

</details>

## Contacto

Si estás trabajando en una aplicación web o una herramienta interna, [escríbeme por LinkedIn](https://www.linkedin.com/in/hvega96/) o a [hecvega96@outlook.com](mailto:hecvega96@outlook.com).
